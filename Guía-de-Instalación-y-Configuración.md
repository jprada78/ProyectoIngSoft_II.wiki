### **Objetivo**
Esta guía explica cómo instalar, configurar y ejecutar el software en un computador o servidor nuevo.

### **Tecnologías utilizadas**
* Node.js
* Express.js
* MySQL
* Firebase Authentication
* Nodemailer
* HTML, CSS y JavaScript

**1. Requisitos previos**
Antes de ejecutar el proyecto, el equipo o servidor debe tener instalado lo siguiente:

* Node.js versión 18 o superior
* MySQL Server
* Git
* Un navegador web moderno
* Una cuenta de Firebase configurada para autenticación con Google
* Una cuenta de correo para envío de notificaciones por email

**2. Clonar el repositorio**
Abrir una terminal y ejecutar:

git clone https://github.com/USUARIO/NOMBRE-DEL-REPOSITORIO.git

cd NOMBRE-DEL-REPOSITORIO

Reemplazar:

* USUARIO por el nombre del propietario del repositorio
* NOMBRE-DEL-REPOSITORIO por el nombre real del proyecto

**3. Estructura general del proyecto**
El proyecto está dividido en dos partes:

* frontend/: contiene las vistas HTML, CSS y JavaScript del cliente
* backend/: contiene el servidor Express, la lógica de negocio y la conexión a MySQL

**4. Instalación de dependencias**
Entrar a la carpeta del backend e instalar las dependencias:

cd backend

npm install

Si el proyecto no tiene aún node_modules, este paso es obligatorio.

**5. Configuración de la base de datos**

**5.1 Crear la base de datos**
Ingresar a MySQL y crear la base de datos del sistema:

CREATE DATABASE nombre_base_datos;

**5.2 Seleccionar la base de datos**

USE nombre_base_datos;

**5.3 Crear las tablas**
Se deben crear las tablas necesarias para el funcionamiento del sistema, por ejemplo:

* usuarios
* inventario
* ventas
* gastos
* corresponsal
* configuracion_notificaciones
* estado_alertas_stock

Si el proyecto ya incluye un script .sql, ejecutarlo directamente.

Si no, se deben crear las tablas con la estructura definida en el desarrollo del proyecto.

**6. Configuración de variables de entorno**
Dentro de la carpeta backend, crear un archivo llamado:

.env

y agregar la configuración correspondiente.

Ejemplo de archivo .env: 
* PORT=3000

* DB_HOST=localhost
* DB_USER=root
* DB_PASSWORD=tu_password
* DB_NAME=nombre_base_datos
* DB_PORT=3306

* GOOGLE_ADMIN_EMAIL=correo_autorizado@gmail.com

* FIREBASE_PROJECT_ID=tu_project_id
* FIREBASE_CLIENT_EMAIL=tu_client_email
* FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nTU_CLAVE_PRIVADA\n-----END PRIVATE KEY-----\n"

* SMTP_HOST=smtp.gmail.com
* SMTP_PORT=465
* SMTP_SECURE=true
* SMTP_USER=tu_correo@gmail.com
* SMTP_PASS=tu_app_password
* SMTP_FROM="SmartControl <tu_correo@gmail.com>"
* Notas importantes
* FIREBASE_PRIVATE_KEY debe copiarse respetando los \n
* SMTP_PASS no debe ser la contraseña normal del correo si se usa Gmail, sino una App Password
* GOOGLE_ADMIN_EMAIL debe coincidir con la cuenta de Google autorizada para ingresar al sistema

**7. Configuración de Firebase**
Para que el inicio de sesión con Google funcione correctamente:

* Crear un proyecto en Firebase
* Habilitar Authentication
* Activar el proveedor Google
* Agregar los dominios autorizados en Firebase Authentication
* Descargar o copiar las credenciales de Firebase Admin
* Guardarlas en el archivo .env
* Dominios autorizados

Si el proyecto se ejecuta localmente o en producción, se deben agregar dominios como:

* localhost
* dominio del hosting o servidor desplegado
* dominio de Render si se usa Render

**8. Ejecutar el servidor**
Desde la carpeta backend, ejecutar:

node server.js

Si todo está correcto, el sistema debe mostrar en consola un mensaje similar a:

Servidor corriendo en puerto 3000

**9. Acceder al sistema**
Abrir en el navegador:

http://localhost:3000

Desde esa ruta se cargará el frontend servido por Express.

**10. Funcionalidades configuradas**
Al completar la instalación, el sistema debe permitir:

* Registro e inicio de sesión
* Inicio de sesión con Google
* Gestión de inventario
* Registro de ventas
* Registro de gastos
* Registro de transacciones de corresponsal
* Dashboard con estadísticas
* Alertas de inventario
* Configuración de notificaciones por correo
* Validaciones básicas de seguridad y consistencia de datos

**11. Configuración en un servidor**
Si el sistema se va a instalar en un servidor, además de lo anterior se recomienda:

* instalar Node.js y MySQL en el servidor
* usar variables de entorno seguras
* configurar un proceso persistente con pm2 o un servicio del sistema
* abrir el puerto correspondiente en firewall si aplica
* usar HTTPS en producción
* configurar correctamente los dominios autorizados en Firebase
* Ejemplo con PM2
* npm install -g pm2
* pm2 start server.js --name smartcontrol
* pm2 save

**12. Problemas comunes**
Error de conexión a MySQL

Verificar:

* host
* usuario
* contraseña
* nombre de la base de datos
* puerto

Error al iniciar sesión con Google

Verificar:

* proveedor Google activado en Firebase
* dominio autorizado
* variables de entorno de Firebase correctas
* GOOGLE_ADMIN_EMAIL configurado correctamente

Error al enviar correos

Verificar:

* SMTP_USER
* SMTP_PASS
* SMTP_FROM
* acceso SMTP de la cuenta utilizada

Error al cargar inventario, ventas o dashboard

Verificar:

* que las tablas existan
* que el backend esté corriendo
* que la base de datos tenga la estructura correcta

**13. Comandos principales**
Instalar dependencias

cd backend

npm install


Ejecutar servidor

node server.js

Abrir aplicación

http://localhost:3000

**14. Recomendaciones finales**
* No subir el archivo .env al repositorio
* Mantener credenciales de Firebase y correo fuera del código fuente
* Probar primero en local antes de desplegar en producción
* Verificar la base de datos y los dominios autorizados antes de presentar el sistema