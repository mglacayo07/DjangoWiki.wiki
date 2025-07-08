### ✅ Requisitos previos
Antes de comenzar, asegúrate de tener:

* Python instalado (python3 --version)
* pip instalado (pip3 --version)
* Acceso a la terminal
* (Opcional pero recomendado) Un entorno virtual para aislar tu proyecto

### 🔧 1. Crear y activar un entorno virtual
```
# Crea un directorio para tu proyecto
mkdir mi_proyecto_django
cd mi_proyecto_django

# Crea un entorno virtual
python3 -m venv env

# Activa el entorno virtual
source env/bin/activate
```

### 📦 2. Instalar Django
Con el entorno virtual activado:
```
pip install django
```
Verifica la instalación:
```
django-admin --version
```

### 🚀 3. Crear un nuevo proyecto Django
```
django-admin startproject mi_proyecto .
```
_El punto (`.`) al final es para crear el proyecto en el directorio actual. Si no lo pones, se creará una subcarpeta._

### 🧪 4. Ejecutar el servidor de desarrollo
```
python manage.py runserver
```
Luego abre tu navegador y entra a:  
[http://127.0.0.1:8000/](http://127.0.0.1:8000/). 
Si ves la página de bienvenida de Django, ¡ya está funcionando!  
### 🏗️ 5. Crear una app dentro del proyecto
```
python manage.py startapp mi_app
```
Agrega la app a tu proyecto en el archivo `mi_proyecto/settings.py`, en la lista `INSTALLED_APPS`:
```
INSTALLED_APPS = [
    ...
    'mi_app',
]
```
### 🧱 6. Crear y aplicar migraciones de base de datos
```
python manage.py makemigrations
python manage.py migrate
```
### 👤 7. Crear un superusuario (para el admin)
```
python manage.py createsuperuser
```
Ingresa usuario, correo y contraseña cuando te lo pida.
### 🛠️ 8. Acceder al panel de administración
Ejecuta de nuevo el servidor (si no está corriendo):
```
python manage.py runserver
```
Y entra a:
[http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin).  



















