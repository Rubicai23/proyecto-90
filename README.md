# PROYECTO 90

App web de entrenamiento de 90 días (fuerza + portería de fútbol siete) en un único archivo HTML, sin dependencias.

- Inicio del reto: lunes 7 de diciembre de 2026 · Fin: 6 de marzo de 2027 (Europe/Madrid).
- Abre `index.html` en el navegador. Los datos se guardan en `localStorage`; usa Más → Datos para exportar/importar una copia JSON.
- No envía notificaciones: los recordatorios se gestionan fuera de la app.

## Versión 2026.12.06-4 (asistente de voz) y 2026.12.06-2

- Corrección de desbordes y zonas seguras del iPhone (selector de hora, «Mi porqué», navegación inferior).
- Voz en español con gestor propio para Safari iOS: probar voz, velocidad, repetir, cuenta atrás de 5 s y errores visibles.
- Sonidos distintos para empezar, descansar y terminar, con volumen y botón de prueba.
- Vibración solo si el navegador la admite (Safari en iPhone no).
- Pantalla activa durante el entreno (Screen Wake Lock) cuando existe, recuperada al volver.
- Entrenamiento guardado automáticamente: se puede reanudar tras cerrar la app.
- Aviso de versión nueva sin tocar los datos locales. Punto de restauración: rama `backup-v1-2026-12-06`.


### v2026.12.07-1
- Cada sesión tiene 3 fases: calentamiento (5 min), entrenamiento principal y vuelta a la calma (4-5 min de estiramientos), con figuras SVG, voz, temporizador, pausa, repetir y barra de progreso por fase.
- Duración estimada actualizada (incluye calentamiento y estiramientos). En semanas 1-2, 2 rondas por defecto; se puede subir a 3.
- Los datos guardados no cambian de formato.

### v2026.12.07-2 · Hábitos saludables
- Nueva pestaña **Hábitos** con 4 apartados: Agua, Descanso, Comida y Energía/recuperación.
- **Registro rápido (30 s)** en Hoy: horas de sueño, agua aproximada, energía y recuperación (todo opcional, guardado al tocar, actualizable por la noche). Si hay señales de cansancio sugiere sesión adaptada o descanso, sin bloquear el entrenamiento.
- Agua: +250/+500/otra cantidad, total del día de golpe, deshacer y −250, barra, objetivo orientativo ajustable (1,5 L inicial) y gráfica de 7 días.
- Sueño: hora de dormir/levantarse con cálculo automático, objetivo 8 h 30, calidad opcional, media semanal, gráficas, rutina nocturna y recomendaciones.
- Comida: solo catálogo de ideas de menos de 5 minutos (sin calorías ni registro).
- Logros de constancia en hábitos **sin XP**; el sistema de XP y niveles no cambia.
- Informe del domingo ampliado con medias de hábitos, posibles relaciones (solo con datos reales) y recomendaciones.
- Recordatorios: archivo `recordatorios-habitos.ics` para Calendario y pasos para Recordatorios/Siri (07:00, 11:00 L-V, 16:00, 22:15).
- Almacenamiento: los hábitos van en una clave aparte (`proyecto90.habits`); `proyecto90.v1` no cambia de formato. La copia JSON incluye ambos.

### v2026.12.07-3 · Merienda después de entrenar
- Horario: 15:15 almuerzo · 16:00 agua antes de entrenar · 17:00 entreno · 18:00 agua y merienda de recuperación · 21:00 cena. Ya no se recomienda merendar antes de entrenar.
- Recordatorios: 16:00 pasa a «Beber agua antes de entrenar» y se añade 18:00 «Beber agua y merendar después de entrenar» (`recordatorios-habitos.ics` actualizado).
- Al terminar el entrenamiento (y en Hoy hasta las 21:00) aparece «Después de entrenar»: agua y 2-3 ideas de merienda.
- Catálogo sin leche como bebida, con nuevas meriendas de recuperación y desayunos sin báscula.
- Ajuste «Alimentos que no me gustan» en Hábitos → Comida: oculta las ideas que los llevan (leche marcada por defecto).
- Datos: solo se añaden campos nuevos a `proyecto90.habits`; entrenos, XP y logros no cambian.

### v2026.12.07-4 · Logotipo e iconos
- Logotipo oficial (portero + anillo de 90 días) recortado sin márgenes blancos y usado como favicon (16, 32 e `.ico`), Apple Touch Icon (180), iconos PWA (192, 512) y maskable (192, 512) en `icons/`, y junto al título en Hoy.
- `manifest.webmanifest` con `display: "browser"`: el acceso directo sigue abriéndose en Safari y comparte sus datos guardados.
- Los datos de `localStorage` no cambian.

### v2026.12.08-1 · Mente: bienestar mental y desarrollo personal
- Nueva pestaña **Mente** con 5 apartados: Lectura, Respirar, Diario, Control (preocupaciones) y Sin móvil.
- Lectura: objetivo orientativo de 15-20 min, biblioteca (leyendo / quiero leer / leídos), libro actual, minutos y páginas opcionales, reflexiones y frases favoritas, estadísticas e ideas de novelas y otros géneros.
- Respirar: sesiones guiadas (respiración 4-6 sin retenciones, atención plena, 5-4-3-2-1) de 1, 3 o 5 minutos con animación, temporizador y voz, y acceso rápido «Necesito desconectar» (2 min).
- Diario nocturno opcional (5 preguntas) con autoguardado, consulta, edición y borrado. Solo se guarda en el dispositivo.
- Control: distinguir lo que puedo y no puedo controlar, acciones concretas y ejercicios para pensamientos repetitivos, incertidumbre y salud (sin diagnósticos).
- Sin móvil: objetivos flexibles de 30 min al despertar y antes de dormir, marcados a mano (la web no puede leer el Tiempo de uso).
- El registro rápido incluye ánimo, estrés, lectura, respiración y desconexión (todo opcional). El informe del domingo incluye la mente y relaciones basadas solo en datos registrados.
- Logros de mente sin XP; el ánimo nunca puntúa.
- Almacenamiento: nueva clave `proyecto90.mind`; las demás no cambian. La copia JSON incluye el diario.


### v2026.12.09-1
- Botón «Mover la semana un día» (Hoy): hoy pasa a descanso justificado (la racha sigue) y las sesiones de lunes a viernes se desplazan un día. El domingo sigue siendo descanso y el lunes vuelve el plan normal. Se puede restablecer.
- Nuevo campo `ov` en los datos (con migración automática); los datos anteriores no se tocan.
- La bonificación semanal cuenta las sesiones según el plan del día, no solo de lunes a viernes.
