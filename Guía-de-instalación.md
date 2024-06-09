# Guía de Instalación

Sigue estos pasos para instalar y configurar el proyecto en tu entorno local:

## Clonar el Repositorio

## Recomendación actualizar Visual Basic a su versión mas reciente en caso de que se use este entorno

## Configurar la Base de Datos

1. Abre el archivo `appsettings.json` en tu editor de texto favorito.

2. Actualiza la cadena de conexión de la base de datos con tus credenciales de MySQL:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Port=3306;Database=nombre_base_de_datos;Uid=usuario;Pwd=contraseña;"
}

