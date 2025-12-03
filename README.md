# 📩 Sistema de Mensajería con Envío de Archivos e Imágenes

## 📘 Descripción General

Este proyecto consiste en una aplicación web de mensajería que permite a los usuarios enviar y recibir mensajes, imágenes y archivos de forma segura. El sistema está orientado a mejorar la comunicación social y profesional mediante una interfaz intuitiva que permite la interacción en tiempo real entre usuarios del mismo rol.

---

## 🎯 Objetivos del Proyecto

* Desarrollar una plataforma de comunicación robusta y eficaz para el intercambio de mensajes, imágenes y archivos.
* Facilitar la comunicación colaborativa entre usuarios con roles definidos.
* Proporcionar una interfaz intuitiva que permita la comunicación rápida, segura y en tiempo real.

---

## 📍 Alcance del Proyecto

Esta versión incluye:

* Sistema de registro y autenticación
* Interfaz de chat con envío de texto, imágenes y archivos
* Descarga de archivos recibidos
* Lista de contactos basada en roles
* Estados de actividad (activo/inactivo)
* Buscador de usuarios
* Panel básico para gestión de chats y contactos

**Futuras versiones incluirán:**
mensajes de voz, videollamadas, notificaciones push, cifrado avanzado y más funcionalidades multimedia.

---

## ⚙️ Funcionalidades Principales

### 🔐 Registro y Autenticación

* Creación de cuenta con datos personales, usuario, contraseña, rol e imagen de perfil.

### 🔑 Inicio de Sesión

* Autenticación mediante usuario y contraseña.

### 💬 Interfaz de Chat

* Envío y recepción de mensajes.
* Envío de imágenes y archivos.
* Descarga de archivos recibidos.

### 🧩 Restricción por Rol

* Solo pueden comunicarse usuarios que compartan el mismo rol.

### 🟢 Estado de Usuarios

* Indica si un usuario está activo o inactivo.

### 🧑‍🤝‍🧑 Lista de Contactos

* Contactos organizados según el rol del usuario.

### 🔎 Buscador de Usuarios

* Búsqueda por nombre o apellido.

---

## 🛠 Tecnologías y Librerías Utilizadas

### **Frontend**

* HTML
* CSS
* JavaScript

### **Backend**

* PHP (recomendado 8.x)

### **Base de Datos**

* MySQL

### **Librerías**

* **jQuery** (peticiones y funciones JS)
* **SweetAlert** (alertas visuales)
* **PHPMailer** (si se usa envío de correos)
* **Fetch/Ajax** según módulos del sistema

---

# 🚀 INSTALACIÓN COMPLETA (PASO A PASO)

A continuación se detalla TODO lo necesario para ejecutar correctamente el proyecto desde cero.

---

# 🟦 1. Clonar el repositorio

Abre Git Bash, CMD o PowerShell y ejecuta:

``` bash
git clone https://github.com/usuario/nombre-del-repo.git
```

------------------------------------------------------------------------

# 2. Instalar un servidor local

Necesitas un entorno que incluya:

-   **Apache** (servidor web)
-   **PHP**
-   **MySQL**
-   **phpMyAdmin**

Recomendado: **XAMPP**

------------------------------------------------------------------------

# 🟦 3. Mover el proyecto a la carpeta del servidor

Después de clonar, mueve la carpeta del proyecto a:

    C:\xampp\htdocs\

Ejemplo:

    C:\xampp\htdocs\sistema-mensajeria\

------------------------------------------------------------------------

# 🟦 4. Iniciar servicios del servidor

Abre **XAMPP Control Panel** y enciende:

-   Apache
-   MySQL

------------------------------------------------------------------------

# 🟦 5. Crear e importar la base de datos

### 📌 1. Ingresar a phpMyAdmin

En tu navegador:

    http://localhost/phpmyadmin

### 📌 2. Crear una base de datos nueva

Ejemplo:

    mensajeria_db

### 📌 3. Importar el archivo `.sql`

En phpMyAdmin:

1.  Seleccionar la BD creada\
2.  Ir a **Importar**\
3.  Seleccionar el archivo ubicado en:

```{=html}
<!-- -->
```
    /database/mensajeria.sql

4.  Clic en **Ejecutar**

------------------------------------------------------------------------

# 🟦 6. Configurar la conexión a la base de datos

Editar el archivo:

    config/conexion.php

Ejemplo:

``` php
<?php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "mensajeria_db";

$conexion = new mysqli($host, $user, $pass, $db);

if ($conexion->connect_error) {
   die("Error de conexión: " . $conexion->connect_error);
}
?>
```

------------------------------------------------------------------------

# 🟦 7. Instalar librerías adicionales (si aplica)

## 📌 PHPMailer (Opcional)

Solo si el proyecto usa correos.

1.  Instalar Composer (si no está instalado).
2.  Ejecutar en la carpeta del proyecto:

``` bash
composer require phpmailer/phpmailer
```

Esto crea la carpeta:

    /vendor

y habilita el uso de PHPMailer.

------------------------------------------------------------------------

# 🟦 8. Ejecutar el sistema

Una vez configurado todo:

En el navegador, ingresar:

    http://localhost/sistema-mensajeria/

o:

    http://localhost/sistema-mensajeria/index.php

El sistema estará operativo.

------------------------------------------------------------------------

# 📁 Estructura del Proyecto

``` bash
/assets
/backend
/frontend
/database
├── mensajeria.sql
/config
├── conexion.php
index.php
README.md
```

