El frontend sera hecho con Reactjs por su versatilidad y la experiencia del equipo con el manejo de este, el código realizado se encuentra en la carpeta ReactAvanceProyecto en la base del proyecto.

Para poder ejecutar Reactjs dentro de un contenedor de docker es necesario primero crear la imagen de este con el comando 

`docker build -f react-image .`

Después, para crear el contenedor con la aplicación, se ejecuta el comando 

`docker run --env-file ./.env -v ${pwd}\src:/app/src:ro -d -p 3000:3000 --name react-app react-image`

Es necesario señalar que este comando funciona en Powershell. 

Dados los argumentos entregados se ve que al contenedor se le vincularán los archivos de la carpeta src, pero este solo podra leer estos desde la carpeta original.