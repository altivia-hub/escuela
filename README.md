# Agenda Escolar — versión ampliada

Esta actualización conserva el diseño colorido, el horario de lunes a viernes y las 12 materias. También mantiene la misma clave de almacenamiento de tareas (`agenda-escolar-tasks-v1`) para que las tareas existentes sigan apareciendo cuando se actualice el mismo sitio en el mismo navegador.

## Funciones nuevas
- Buscador de tareas y filtros: todas, hoy, atrasadas, urgentes y terminadas.
- Editar y eliminar tareas.
- Calificaciones por materia y promedio simple de las notas registradas.
- Registro de exámenes con cuenta regresiva y temas para estudiar.
- Apuntes organizados por materia.
- Temporizador de concentración Pomodoro (25 minutos y descanso de 5 minutos).
- XP y niveles por tareas completadas.
- Estadísticas de progreso.
- Exportar un respaldo JSON de tareas, notas, exámenes, calificaciones y actividad; también permite restaurarlo.
- Caché de PWA actualizado a `agenda-escolar-v4` para solicitar la versión reciente.

## Actualizar GitHub Pages
1. Descomprime este ZIP en tu Mac.
2. Abre la carpeta `agenda_escolar`.
3. En tu repositorio GitHub usa **Add file → Upload files**.
4. Sube el contenido de `agenda_escolar` a la raíz del repositorio: `index.html`, `sw.js`, `manifest.webmanifest` y la carpeta `icons` completa.
5. Acepta reemplazar los archivos existentes y pulsa **Commit changes**.
6. Espera a que GitHub Pages termine de publicar. Luego cierra completamente Agenda Escolar en el iPhone y vuelve a abrirla con conexión a internet.

## Datos y respaldo
- Las tareas permanecen en `localStorage` bajo la clave anterior, por lo que no hay que borrar datos del sitio ni desinstalar la app.
- Las nuevas funciones guardan sus datos localmente en el navegador de cada dispositivo.
- Antes de hacer cambios grandes, usa **Más → Guardar respaldo** y conserva el archivo JSON en un lugar seguro.
- No borres los datos de Safari ni los datos del sitio: eso puede eliminar lo guardado localmente.

## Nota sobre notificaciones
Esta versión conserva el permiso y los recordatorios del navegador mientras la aplicación está activa. No incorpora todavía un servidor de notificaciones push programadas; por eso no se garantiza que los avisos de tareas aparezcan después de cerrar la app.

## Privacidad y límites
No hay cuentas ni sincronización entre amigos/dispositivos. Los datos quedan en el almacenamiento local del navegador. El promedio es una media simple de las calificaciones registradas; no pondera por porcentajes.
