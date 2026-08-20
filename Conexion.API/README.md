# Conexión a la API de Gemini

Este repositorio contiene la configuración e integración en Python utilizando la librería oficial `google-genai` para conectarse con el modelo `gemini-3.1-flash-lite`, desarrollada para la asignatura **Desarrollo de Aplicaciones con IA**.

## 🛠️ Estructura del Proyecto

* `app_gemini.py`: Script principal que carga las credenciales desde el archivo `.env` y realiza la petición de prueba al modelo de Gemini.
* `prueba_entorno.py`: Script secundario para verificar el estado del entorno virtual y probar la conectividad a internet.
* `requisitos.txt`: Lista de dependencias principales del proyecto (`google-genai`, `python-dotenv`, `requests`).
* `.env`: Archivo de configuración local donde se almacena la variable `GEMINI_API_KEY` (excluido de Git por seguridad).

## 🚀 Requisitos e Instalación

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/Laufranco/Conexion.API.git
   cd Conexion.API

   pip install -r requisitos.txt

   GEMINI_API_KEY=tu_api_key_de_google_ai_studio

   python app_gemini.py
   python prueba_entorno.py