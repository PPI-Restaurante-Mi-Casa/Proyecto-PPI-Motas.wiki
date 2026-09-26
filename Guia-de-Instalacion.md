# ⚙️ Guía de Instalación y Ejecución Local

Sigue estos pasos para desplegar el entorno de desarrollo en tu máquina local.

## 1. Clonar el repositorio
\`\`\`bash
git clone https://github.com/PPI-Restaurante-Mi-Casa/Proyecto-PPI-Motas.git
cd Proyecto-PPI-Motas
\`\`\`

## 2. Crear y activar el entorno virtual
\`\`\`bash
# En Windows
python -m venv venv
source venv/Scripts/activate
\`\`\`

## 3. Instalar dependencias
Asegúrate de estar en la raíz del proyecto donde se encuentra el archivo `requirements.txt`.
\`\`\`bash
pip install -r requirements.txt
\`\`\`

## 4. Ejecutar Migraciones de Base de Datos
Prepara las tablas del sistema utilizando los modelos definidos.
\`\`\`bash
python manage.py makemigrations
python manage.py migrate
\`\`\`

## 5. Iniciar el servidor
\`\`\`bash
python manage.py runserver
\`\`\`
El proyecto estará disponible en `http://127.0.0.1:8000/`.