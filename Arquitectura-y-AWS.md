# ☁️ Arquitectura del Sistema e Integración Cloud (AWS)

El proyecto Motas está construido con una arquitectura monolítica modular en Django, diseñada para una futura migración a la nube utilizando **Amazon Web Services (AWS)**. 

La transición de nuestro entorno local al entorno de producción en AWS se estructura de la siguiente manera:

### 1. Despliegue del Core (Lógica de Negocio)
* **Estado Actual:** Servidor local de desarrollo (`manage.py runserver`).
* **Integración AWS:** La carpeta `core` y la lógica de enrutamiento se desplegarán en una instancia de **Amazon EC2** (Elastic Compute Cloud) o mediante **AWS Elastic Beanstalk**, garantizando alta disponibilidad y balanceo de carga para el tráfico de la plataforma.

### 2. Gestión de Base de Datos (Modelos)
* **Estado Actual:** Base de datos relacional local (`db.sqlite3`).
* **Integración AWS:** Los modelos y migraciones de la aplicación se conectarán a **Amazon RDS** (Relational Database Service) configurado con PostgreSQL. Esto asegura copias de seguridad automatizadas, seguridad de los datos clínicos de las mascotas y escalabilidad vertical.

### 3. Almacenamiento de Recursos Estáticos (Frontend)
* **Estado Actual:** Hojas de estilo y archivos multimedia gestionados en carpetas locales (`mi_app/static/`).
* **Integración AWS:** Todo el contenido estático pesado (imágenes de mascotas, logos, CSS) será migrado a un bucket de **Amazon S3** (Simple Storage Service) y distribuido mediante Amazon CloudFront, reduciendo la latencia de carga de la interfaz.