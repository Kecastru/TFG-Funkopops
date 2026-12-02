# Funko Pops Collection

Aplicación web *full-stack* diseñada para que los coleccionistas de Funko Pops puedan organizar su inventario personal, gestionar sus listas de deseos (*wishlists*) y compartir su perfil público con otros usuarios.


## ✨ Funcionalidades principales

* **Gestión de colección personal:** Añadir, editar y eliminar figuras del inventario propio.
* **Catálogo y búsqueda:** Exploración de figuras con filtrado rápido.
* **Perfil social:** Visualización pública de las colecciones de otros coleccionistas.
* **Sistema de autenticación:** Registro, inicio de sesión y gestión segura de sesiones en PHP.


## 🛠️ Tecnologías utilizadas

* **Frontend:** HTML5, CSS3, JavaScript
* **Backend:** PHP
* **Base de datos:** MySQL
* **Infraestructura:** Docker y Docker Compose

## 📁 Estructura del proyecto

```text
├── database/          # Scripts SQL de creación de tablas y datos iniciales
├── public/            # Raíz web pública (vistas, CSS, JS e imágenes)
├── src/               # Lógica de backend en PHP, controladores y conexión a BD
├── Dockerfile         # Configuración de la imagen PHP/Apache
└── docker-compose.yml # Orquestación de contenedores (Servidor Web + MySQL)
```

---

## ⚙️ Despliegue de la aplicación (Entorno Local)

### Requisitos Previos para usar la aplicación

Antes de comenzar, asegúrate de tener instalados en tu sistema:

* Docker
* Docker Compose
* Git

### Instalación y Despliegue

1. **Clonar el repositorio.**
   Ejecuta el siguiente comando para clonar el proyecto y entrar en su carpeta:
   ```bash
   git clone https://github.com
   cd TFG-Funkopops
   ```

2. **Levantar los contenedores.**
   Para iniciar los servicios en segundo plano, ejecuta:
   ```bash
   docker-compose up -d
   ```
   *Notas:*
   * La primera vez que inicies los servicios, puede tardar unos minutos en configurarse completamente.
   * Una vez que los contenedores se han levantado, ya se puede iniciar la aplicación.
   * La base de datos se instala automáticamente con este comando al venir incorporada en el proyecto.

3. **Verificar que los contenedores están corriendo:**
   Comprueba el estado de los contenedores con:
   ```bash
   docker ps
   ```

4. **Acceder a la aplicación:**
   Para acceder a la aplicación web solo se debe abrir la siguiente URL desde el navegador:
   * `http://localhost:8080`

### Detener y reiniciar los contenedores

* **Si deseas detener los contenedores en ejecución:**
  ```bash
  docker compose down
  ```
* **Para volver a iniciarlos:**
  ```bash
  docker compose up -d
  ```
* **Eliminar los contenedores y datos persistentes:**
  Si quieres eliminar los contenedores junto con los volúmenes y datos almacenados:
  ```bash
  docker compose down -v
  ```

     - Si quieres eliminar los contenedores junto con los volúmenes y datos almacenados:<br>
       - docker compose down -v<br>
