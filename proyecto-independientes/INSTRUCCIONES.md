# Proyecto 1 — Finanzas de trabajadores independientes en Perú

Instrucciones de trabajo para Claude (o cualquier colaborador). Léelas completas antes de hacer nada.

---

## 1. Contexto

Rosy es Senior de I+D en una consultora de investigación de mercado: socióloga (PUCP), con experiencia cualitativa y cuantitativa y en automatización con IA. Quiere pasar a Product Management / UX Research en fintech o en una organización grande. Toda su trayectoria fue como empleada dependiente, así que su trabajo es confidencial y no tiene autoría visible.

Este proyecto es el **caso central de su portafolio**: el único donde todas las decisiones son suyas. Su sentido viene del research `../index.html`, que fija cuatro condiciones para que un proyecto propio cuente como evidencia y no como ejercicio:

1. Usuarios reales (aunque sean pocos).
2. Una decisión tomada frente a una alternativa, documentada.
3. Una métrica que ella define y mide.
4. Algo que falla y lo que cambió por eso.

**Tesis narrativa:** una persona que siempre fue dependiente investiga la vida financiera de quienes no lo son.

## 2. Problema a explorar (hipótesis, no conclusión)

Los trabajadores independientes en Perú que emiten recibos por honorarios (renta de cuarta categoría) tienen ingresos irregulares. Suponemos que les cuesta:
- separar lo que corresponde a impuestos y retenciones;
- prever meses de bajos ingresos;
- entender sus obligaciones con SUNAT.

Todo esto es **hipótesis**. La fase 1 existe para confirmarla o descartarla.

## 3. Reglas de trabajo (obligatorias)

- **Antes de ejecutar cualquier tarea, muestra los pasos y espera confirmación.**
- **Antes de modificar, sobrescribir o eliminar un archivo, muestra exactamente qué cambia y espera confirmación.**
- Si algo no está claro, pregunta.
- Respuestas directas, sin relleno. Si das opciones: máximo 3, con una recomendación clara.
- Idioma: el que use Rosy (por defecto español).
- Prioriza el análisis narrativo y sociológicamente preciso. No conviertas los hallazgos en listicles ni aplanes la complejidad.
- Todo texto público (case study, LinkedIn, Substack) debe sonar a la voz profesional de Rosy, no a plantilla.
- Registra cada decisión importante en `../memory.md` con fecha.

## 4. Reglas de integridad y ética

- **No inventes cifras, normas, citas ni fuentes.** Las estadísticas de informalidad (INEI) y las reglas tributarias (SUNAT: cuarta categoría, retenciones, suspensión de retenciones, topes) se verifican en la fuente oficial vigente antes de usarlas. Si no puedes verificar algo, márcalo como `[VERIFICAR]`.
- **El producto no da asesoría tributaria.** Ayuda a organizar y a entender, y deriva lo legal a SUNAT o a un contador. Cualquier cálculo tributario lo revisa un contador antes de mostrarse a usuarios.
- **No se manejan datos financieros reales sensibles** (claves SOL, cuentas bancarias, DNI) en ningún prototipo. Las pruebas usan datos ficticios o rangos.
- **Consentimiento informado** en cada entrevista: propósito, grabación, uso en el portafolio de forma anonimizada, derecho a retirarse.
- Anonimiza a los participantes con un código (P01, P02…) y no publiques citas que permitan identificarlos.
- Separa con claridad lo **observado** (dato), lo **interpretado** (insight) y lo **supuesto** (hipótesis).

## 5. Fases y entregables

Cada fase termina con un entregable en la carpeta indicada y una entrada en `memory.md`. No pases a la siguiente fase sin el OK de Rosy.

### Fase 0 — Desk research (3–4 días)
- Panorama del trabajador independiente en Perú: tamaño, perfil e informalidad. Solo fuentes oficiales o académicas, con link.
- Reglas básicas de cuarta categoría, explicadas en lenguaje simple y marcadas `[VERIFICAR]` hasta confirmarlas.
- Benchmark de 3–5 soluciones existentes (apps de finanzas personales, herramientas de bancos o fintech locales, plantillas de Excel): qué resuelven y qué no.
- **Entregable:** `00-desk-research/panorama.md`

### Fase 1 — Validación del problema (2 semanas)
- Screener para reclutar: independientes que emiten recibos por honorarios, con mezcla de edad, rubro e ingreso. Evita que todos sean conocidos de Rosy del mismo rubro.
- Guía de entrevista semiestructurada (45 min) centrada en comportamiento pasado real ("cuéntame la última vez que…"), no en opiniones sobre una app hipotética.
- 8–10 entrevistas.
- **Criterio go/no-go, definido antes de entrevistar:** al menos la mitad describe *de forma espontánea* un dolor concreto con la irregularidad de ingresos o con impuestos. Si no se cumple, documenta el hallazgo y propón un pivote (máximo 3 opciones).
- **Entregables:** `01-validacion/screener.md`, `01-validacion/guia-entrevista.md`, `01-validacion/consentimiento.md`, notas anonimizadas en `01-validacion/notas/`.

### Fase 2 — Síntesis (1 semana)
- Análisis temático con evidencia: cada insight cita a los participantes (por código) que lo sostienen.
- Mapa de comportamientos y tensiones. Usa la lectura sociológica: qué normas, miedos o estrategias informales aparecen (por ejemplo, el "colchón" mental, la desconfianza en SUNAT, los ingresos mezclados con los gastos del hogar).
- Segmentos o arquetipos *solo si los datos los sostienen*.
- **Entregable:** `02-sintesis/hallazgos.md` + un esquema visual.

### Fase 3 — Definición (1 semana)
- Problem statement y jobs-to-be-done.
- 2–3 conceptos de solución. Elige uno y **documenta por qué se descartaron los otros** (condición 2).
- Métrica norte y 2–3 métricas de soporte, con su definición operativa y cómo se medirán (condición 3).
- Spec breve: objetivo, alcance, fuera de alcance, riesgos y supuestos a probar.
- **Entregable:** `03-definicion/spec.md`

### Fase 4 — Prototipo y prueba (2–3 semanas)
- Prototipo de baja fidelidad o no-code/IA: lo mínimo que pruebe el supuesto más riesgoso. Antes de elegir la herramienta, propón opciones (máximo 3).
- Pruebas con 5 usuarios: tareas, observación, métricas definidas en la fase 3.
- **Entregables:** `04-prototipo/` (link o archivos) y `04-prototipo/resultados-pruebas.md`

### Fase 5 — Iteración (1–2 semanas)
- Qué falló, qué cambió y qué evidencia motivó el cambio (condición 4).
- Segunda ronda corta de prueba, si da el tiempo.
- **Entregable:** `05-iteracion/cambios.md`

### Fase 6 — Case study para el portafolio
Estructura: Contexto → Problema e hipótesis → Mi rol → Proceso → **Decisiones y descartes** → Resultado (con cifras reales del proyecto) → Qué aprendí y qué cambiaría.
- Escrito en la voz de Rosy. Sin inflar resultados. Si la muestra es pequeña, dilo.
- Distingue con honestidad que es un proyecto independiente, no experiencia de empleo.
- **Entregable:** `06-case-study/case-study.md` y su versión HTML para el sitio.

## 6. Estructura de carpetas

```
proyecto-independientes/
├── INSTRUCCIONES.md
├── 00-desk-research/
├── 01-validacion/
│   └── notas/
├── 02-sintesis/
├── 03-definicion/
├── 04-prototipo/
├── 05-iteracion/
└── 06-case-study/
```

## 7. Datos pendientes de Rosy (pregúntalos al iniciar)

1. ¿Cuántas horas reales por semana puede dedicar? Con eso se ajusta el calendario (ahora ~10 semanas).
2. ¿Tiene acceso a independientes para reclutar? ¿Por qué canales?
3. ¿Quiere que Rosylabs aparezca en el portafolio como caso secundario?
4. ¿Hay alguna restricción de su empleador actual sobre proyectos paralelos?
