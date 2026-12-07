# Agenda Escolar — primera versión

## Qué incluye
- Crear, editar y completar tareas.
- Materia, fecha/hora, prioridad, notas y recordatorio.
- Listas de hoy, atrasadas y todas.
- Guarda tus tareas localmente en el dispositivo.
- Diseño adaptable a iPhone y opción de instalar como PWA.

## Cómo probarla
1. Descomprime el ZIP.
2. Publica el contenido de esta carpeta en un hosting HTTPS (por ejemplo, GitHub Pages o Netlify).
3. En iPhone abre la dirección publicada en Safari.
4. Pulsa Compartir → Añadir a pantalla de inicio.
5. Abre la app y pulsa Avisos para solicitar permiso.

## Importante sobre notificaciones
Esta versión muestra notificaciones del navegador mientras la app está abierta/activa y revisa recordatorios periódicamente. iOS puede suspender la ejecución cuando la app está cerrada, por lo que NO garantiza avisos programados en segundo plano. Para notificaciones push fiables en iPhone hace falta configurar un servicio push y un servidor/backend, además de publicar la app por HTTPS.

Los datos se guardan en el almacenamiento local del navegador. Si borras los datos de Safari o cambias de dispositivo, podrían perderse. Esta versión no sincroniza entre dispositivos.
