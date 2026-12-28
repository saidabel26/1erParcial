# Despliegue de una página estática en Surge

**Español** | [English](README.en.md)

Práctica de GitHub Actions que automatiza el despliegue de una página HTML en Surge. Los estilos y las animaciones están en `index.html`, así que el flujo publica los archivos directamente, sin compilar la página.

## Vista previa local

Abre `index.html` en el navegador. El título **Simple Website** aparece con un degradado y una animación de entrada. Debajo aparece una segunda línea de texto. La fuente Poppins se carga desde Google Fonts.

## Cómo funciona el despliegue

El [flujo de GitHub Actions](.github/workflows/main.yml) se activa con cada `push` a `main` o `master`. El trabajo `deploy` se ejecuta en Ubuntu y sigue estos pasos.

1. Descarga el contenido del repositorio.
2. Configura Node.js 18 e instala la herramienta de línea de comandos de Surge.
3. Envía el directorio de trabajo completo (`./`) al dominio configurado en `SURGE_DOMAIN` y usa `SURGE_TOKEN` para autenticarse. Ambos valores se leen de los secretos de GitHub Actions.

El flujo no filtra por ruta. Incluso un cambio limitado al README puede activar el despliegue. Para comprobar el resultado de una ejecución, abre **Actions**, selecciona **Deploy to Surge.sh** y revisa el último paso del trabajo `deploy`.
