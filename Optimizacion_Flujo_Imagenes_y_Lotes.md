# Optimización del Flujo de Imágenes y Producción por Lotes — Reels Estudio PWA

## 1. Qué se está optimizando

El objetivo es **maximizar el rendimiento de cada llamada al generador de imágenes (`image-generator`)** dentro de **Reels Estudio PWA**, reduciendo a menos de la mitad el consumo de cuota por ventana móvil (~5 horas) **sin degradar**:

- la calidad visual ni la nitidez en pantalla de celular vertical,
- la riqueza narrativa de **Modalidad Breve** (4–6 escenas) ni de **Modalidad Larga** (10–15+ escenas con capítulos),
- la calidad de guion y sincronización al producir series de 5, 6 o 10 videos,
- ni la **universalidad de la skill** (debe servir igual para poemas cortos, poemas largos, cuentos, obras completas, clases teóricas, exposiciones orales o exámenes).

---

## 2. Problemas reales enfrentados (diagnóstico)

### Problema 1: Autoregeneraciones ocultas de los subagentes `image-generator`
En la práctica, cuando el prompt de una planilla es muy restrictivo o el subagente detecta un detalle menor (un borde, un margen, la orientación de una flechita), **el subagente llama al generador 2 o 3 veces por su cuenta** (`v2`, `v3`, `clean`, ediciones puntuales) antes de devolver el archivo.

**Caso verificado en sesión real (3 videos breves en 9 minutos):**
- Video 1: 1 portada + 2 intentos planilla 1 + 3 intentos planilla 2 = **6 llamadas** (deberían haber sido 2).
- Video 2: 1 portada + 2 intentos planilla 1 + 2 intentos planilla 2 = **5 llamadas** (deberían haber sido 2).
- Video 3: 1 portada + 1 planilla + 1 intento fallido de edición (girar una flecha) = **2 llamadas + 1 error `HTTP 429 RESOURCE_EXHAUSTED`**.
- **Total consumido:** **14 llamadas en 9 minutos** para solo 3 videos breves, agotando la cuota móvil de ~5 horas.

En **Modalidad Larga** (que requiere 1–3 aperturas + 2–3 planillas), ese patrón de reintentos internos puede llevar un solo video de 4–6 llamadas a **10–15 llamadas**, liquidando la cuota en 1 solo video.

### Problema 2: Arquitectura por video aislado (desperdicio por llamada)
Cuando cada video (o cada subagente independiente) pide sus propias imágenes por separado:
- Ningún agente coordina qué figuras necesitan los demás videos de la misma tanda.
- Se queman llamadas separadas con celdas desaprovechadas.
- Si además se piden 2 planillas `2×2` para un video breve (cuando la skill fija 1), el gasto se duplica sin necesidad.

### Problema 3: Límite rígido en `recortar_planilla.py`
Actualmente `recortar_planilla.py` está fijo en **grilla `2×2`** (exige exactamente 4 nombres de salida) o `--single` (1 figura). Aunque el generador entrega imágenes de ~1024×1024 px con resolución suficiente para alojar más figuras nítidas por llamada, el script hoy impide aprovechar grillas mayores.

### Problema 4: Tensión entre agrupar videos y degradar calidad
- **Si hacés 6–10 videos completos en un solo turno** (todos los guiones + todos los `reel.json` en una sola pasada), el modelo sufre fatiga de contexto y degrada los últimos videos (textos más apresurados, menos cuidado en la sincronización y en la elección de plantillas).
- **Si hacés de a 1 video aislado**, mantenés alta calidad de guion pero desperdicias llamadas de imagen si no empaquetás figuras.

### Problema 5: Riesgo de sobre-especificar la skill
La skill `Reels Estudio` es **universal**. No puede incorporar pasos obligatorios pensados para un caso excepcional (como "validar respuestas de examen antes de generar"). Cualquier mejora tiene que funcionar de forma natural para cualquier material académico o literario.

---

## 3. Análisis técnico: límite real de densidad por planilla

Con la resolución estándar del generador (~1024×1024 px):

| Grilla | Figuras / llamada | Celda aprox. | PNG útil (sin margen) | Nitidez en celular (140–220 px CSS) | Riesgo de fallo de grilla / mezcla | Veredicto |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| **`2×2`** | 4 | ~512×512 px | ~350–400 px | Excelente | Bajo | Ideal para **1 video breve suelto** |
| **`3×3`** | **9** | ~340×340 px | **~230–270 px** | **A validar en celular 2×/3×** (escala ~2× en pantallas retina, crítico en `foco`) | Medio (deriva de grilla; mitigado con detección de franjas blancas) | **Candidato experimental** para tandas de 2–3 videos y largos; probar 1 planilla real en celular antes de adoptarlo como estándar |
| **`4×4`** | 16 | ~256×256 px | ~150–180 px | Blanda en pantallas retina | **Alto** (mezcla objetos, invade celdas, desalinea corte) | **No conviene** (degrada y obliga a regenerar) |

**Sobre las portadas (`apertura.jpg`):**
- Como se muestran a **pantalla completa (3:4)**, NO conviene meter 4 portadas en 1 imagen (perderían definición).
- Opciones válidas según necesidad:
  1. **1 portada individual por video** (máxima calidad).
  2. **1–2 portadas compartidas** entre videos de una misma serie/carpeta cuando comparten unidad temática (ahorro directo de cuota).

---

## 4. La propuesta completa (arquitectura universal)

### Pilar 1 — Soporte `--grid 3x3` + detección automática de franjas blancas en `recortar_planilla.py` *(ya implementado)*
- Mantiene `2×2` como valor por defecto (`--grid 2x2`, 100% retrocompatible).
- Soporta `--grid RxC` (en particular `--grid 3x3` para 9 nombres fila por fila).
- **Detección automática de franjas blancas** (proyección horizontal/vertical de tinta en una banda de ±18% alrededor de cada corte ideal) para absorber derivas de grilla sin rebanar figuras (`--no-auto-gutter` si se quiere corte rígido).
- Mantiene `--single` para rescates puntuales y `--thresh` para ajustar recorte sin gastar cuota.

### Pilar 2 — Política anti-reintentos y freno `429` para `image-generator` *(prioridad #1 de ahorro, ya documentada en `SKILL.md`)*
- **Por qué es la prioridad #1:** en los 3 videos analizados, cortar reintentos internos baja el consumo de **14 → 6 llamadas** (ahorro mayor que pasar de `2×2` a `3×3`, que baja de 6 → 4).
- **Nota técnica del entorno:** en Antigravity el coordinador no tiene una tool directa `generate_image`, sino que invoca al subagente `image-generator`, que tiene un loop interno capaz de regenerar `v2`/`v3`. Por eso el freno real combina:
  1. Instrucción explícita en el prompt: *"Generate ONCE and return the saved path immediately. Do NOT regenerate v2/v3 or edit minor details."*
  2. Prompts más limpios (sin sobre-restringir detalles menores que empujen al subagente a auto-corregirse).
  3. **Freno inmediato ante `HTTP 429 RESOURCE_EXHAUSTED`:** detener las llamadas de imagen en seco; nunca reintentar contra una cuota agotada.
- **Control de calidad sin quemar cuota:**
  1. Correr `recortar_planilla.py` sobre el primer resultado.
  2. Si hay `WARNING`, **primero** ajustar `--thresh` (0 llamadas de imagen).
  3. **Solo** si una figura quedó genuinamente amputada o irrecuperable, regenerar **únicamente esa figura** con `--single`.

### Pilar 3 — Escala natural por modo y tamaño de tanda (sin degradar calidad)

| Caso de producción | Planillas de figuras | Portadas | Llamadas totales | Por qué funciona |
| :--- | :--- | :--- | :---: | :--- |
| **1 video breve suelto** (4–6 escenas) | 1 planilla `2×2` (4 figuras) | 1 `apertura.jpg` | **2** | Respeta el estándar actual con máxima resolución por figura. |
| **Tanda de 2–3 videos breves** | **1 planilla `3×3`** (9 figuras = ~3 por video + reutilización) | 1–3 portadas | **2–4** | Explota la llamada al máximo (~3 videos por planilla) sin fatigar el contexto. |
| **Serie de 6 videos breves (en 2 turnos de 3)** | Turno 1: 1 `3×3` (videos 1–3)<br>Turno 2: 1 `3×3` (videos 4–6) | 2–6 portadas | **4–8** (2 planillas) | **Cero degradación**: cada turno mantiene foco en 3 videos y gasta las mismas 2 planillas que hacerlo de golpe. |
| **Serie de 9–10 videos (en 3 turnos de 3)** | 1 `3×3` por turno (3 planillas = 27 figuras) | 3–10 portadas | **6–13** | Escala linealmente y sin apurar guiones. |
| **1 video largo** (10–15+ escenas con capítulos) | **1 planilla `3×3`** (9 figuras) o 2 `3×3` si requiere 12–18 | 1–3 aperturas | **2–5** | Reduce a la mitad o a un tercio las llamadas respecto a `2×2` sin recortar escenas ni variedad visual. |

*Variante opcional para series con temas definidos de entrada:* si el usuario ya tiene los 6 temas cerrados desde el inicio y quiere asegurar estética 100% idéntica entre turnos, se puede hacer un **paso previo liviano** (solo títulos + lista de 18 figuras → generar y recortar las 2 planillas `3×3`) y luego producir los videos en 2 turnos de 3 tomando las figuras ya recortadas. No es obligatorio: trabajar de a 3 por turno con `3×3` ya logra el mismo ahorro de cuota.

### Pilar 4 — Organización de agentes (coordinador central, sin agente extra)

**Quién reúne todo:** el **agente principal (coordinador)** — no se crea un agente adicional para reunir, porque solo agregaría latencia y duplicación de contexto.

**Cuándo se reúne:** **ANTES** de disparar cualquier llamada a `image-generator` (al cierre de la Fase 1 de cada tanda).

```text
FASE 1 — Planificación de la tanda (1 video largo, o 1–3 videos breves)
  • El coordinador redacta los guiones (guion.json) de la tanda.
    (Solo en series muy largas o pesadas delega redacción de texto a subagentes,
    que tienen PROHIBIDO llamar a image-generator.)
  • El coordinador reúne la lista unificada de figuras de la tanda,
    deduplica conceptos repetidos y empaqueta en 1 planilla 3×3 (o 2×2 si es 1 video breve).
  ▼
FASE 2 — Producción en paralelo (1 solo turno)
  ├─ Carril A (Python local, 0 cuota): generar_tts.py en lote para la tanda.
  └─ Carril B (image-generator centralizado): SOLO la(s) planilla(s) empaquetadas
     + portada(s), con regla estricta de 1 solo intento (sin autoregeneración).
  ▼
FASE 3 — Recorte, reparto y control de calidad (Python local)
  • recortar_planilla.py --grid 3x3 (o 2x2) corta los PNG transparentes.
  • El coordinador distribuye cada PNG a la carpeta assets/ del video correspondiente
    (copiando a más de un video si una figura es compartida).
  • Si hay WARNING real: primero ajustar --thresh; solo si falla, 1 rescate --single.
  ▼
FASE 4 — Compilación, validación y catálogo
  • Armado de reel.json con tiempos exactos de timeline.json.
  • Validación mecánica con validar_reel.py (0 errores).
  • Actualización del catálogo con actualizar_biblioteca.py.
```

---

## 5. Consecuencias y riesgos evaluados (mitigación)

| Riesgo | Impacto potencial | Mitigación en la propuesta |
| :--- | :--- | :--- |
| Prohibir reintentos de forma absoluta | Una planilla genuinamente rota dejaría figuras amputadas. | Se prohíbe al subagente reintentar por estética menor; se mantiene el rescate `--single` **solo** ante `WARNING` real de `recortar_planilla.py`. |
| Usar `3×3` con prompts sobrecargados | Si se describen escenas demasiado complejas en 9 celdas, pueden invadirse entre sí. | Descripciones breves, 1 objeto/símbolo claro por celda, márgenes blancos amplios y contorno oscuro cerrado. |
| Usar `3×3` en 1 solo video breve (4 figuras) | Desperdiciaría 5 celdas vacías. | Para 1 video breve suelto se mantiene `2×2`. `3×3` se activa para tandas de 2–3 videos o para videos largos. |
| Hacer 6+ videos en un solo turno | Degradación de guiones y sincronización. | El estándar de producción sigue siendo **tandas de 2–3 videos por turno**; `3×3` alinea exactamente el ahorro de cuota con ese ritmo de trabajo. |

---

## 6. Estado de implementación y próximo paso de validación

1. **`recortar_planilla.py` — IMPLEMENTADO:** soporte `--grid RxC` (`2x2` por defecto, `3x3` listo) + detección automática de franjas blancas.
2. **`SKILL.md` — IMPLEMENTADO:** regla anti-reintentos, freno inmediato ante `429`, coordinador único para `image-generator`, trabajo en tandas de 2–3 videos y documentación de `--grid 3x3` como opción experimental.
3. **Próximo paso de validación empírica (pendiente cuando haya que generar imágenes):** generar **1 sola planilla `3×3` real**, probar el recorte automático y mirarla en celular a tamaño de reel (incluso en escena `foco`) para decidir con evidencia si `3×3` pasa a estándar de tandas/largos o si se reserva para figuras secundarias manteniendo `2×2` para protagonistas.
