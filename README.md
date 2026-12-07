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
