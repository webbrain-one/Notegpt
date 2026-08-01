

Aplicación de Notas Full Stack

Notegpt es una aplicación simple para tomar notas que aprovecha el poder de vanguardia del modelo text-davinci-003 de OPENAI para generar automáticamente el contenido de las notas proporcionadas por el usuario. Construida con MERN STACK, Notegpt ofrece una experiencia de usuario fluida e intuitiva, permitiendo a los usuarios crear y almacenar notas sin esfuerzo, con la opción de generar contenido utilizando la tecnología de procesamiento de lenguaje de punta de OPENAI. La aplicación es completamente escalable y está diseñada para manejar un alto volumen de usuarios, manteniendo tiempos de respuesta rápidos y una seguridad robusta.
Está construida con Vite, React y Node.js. Permite a los usuarios crear, leer y eliminar notas. 

Requisitos
Para ejecutar esta aplicación, necesitas tener Node.js y npm instalados en tu computadora.

Instalación
1. Clonar el repositorio
    git clone https://github.com/Adarsreg/Notegpt.git
2. Instalar dependencias tanto para el frontend como para el backend
    cd Notegpt/frontend
    npm install

    cd ../backend
    npm install


Uso
1. Iniciar el servidor backend

    cd Notegpt/backend/server
    nodemon server
    
Esto iniciará el servidor en http://localhost:5000.

2. Iniciar la aplicación frontend

    cd Notegpt/frontend
    npm run dev
Esto iniciará la aplicación frontend en http://localhost:5000.

Despliegue
El sitio web aún no se ha desplegado. Sin embargo, puedes clonar el repositorio y ejecutarlo en tu sistema local.

NOTA:
Necesitas obtener un mongodb_uri desde el sitio de MongoDB: https://www.mongodb.com/
También necesitas la clave de API de OpenAI desde su sitio web: https://platform.openai.com/account/api-keys

Crea una cuenta y pega tu mongo_db_uri en el archivo .env
Pega tu clave de API de OpenAI en el archivo chatgpt.tsx

Créditos
Vite
React
Node.js
Express
MongoDB
Licencia
Este proyecto está licenciado bajo la Licencia MIT.

CAPTURA DE PANTALLA:

![Screenshot (25)](https://user-images.githubusercontent.com/97781350/236697926-4a79c6cf-7b93-4345-a7ca-a727b8c9ed38.png)
![Screenshot (26)](https://user-images.githubusercontent.com/97781350/236697913-d3e446cf-658f-4928-bbc8-d4514c951a63.png)
