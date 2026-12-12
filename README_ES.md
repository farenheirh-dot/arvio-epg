# EPG personalizado para ARVIO con iptv-org

Este paquete contiene un `custom.channels.xml` inicial con 96 identificadores XMLTV únicos tomados de la última M3U auditada (311 entradas; 171 entradas tienen tvg-id y 96 IDs distintos).

## Importante: privacidad
No subas tu M3U completa a un repositorio público: puede contener URLs de streaming, tokens o credenciales. Este paquete no incluye la M3U ni sus enlaces. Solo incluye el mapa de canales/EPG.

## Cómo instalarlo
1. En GitHub, crea un repositorio nuevo y **público**, por ejemplo `arvio-epg`.
2. Descomprime este ZIP y sube su contenido a la raíz del repositorio. Deben quedar:
   - `custom.channels.xml`
   - `.github/workflows/update-epg.yml`
   - `README_ES.md`
3. Abre la pestaña **Actions** del repositorio. Si GitHub solicita habilitar workflows, acepta.
4. En **Settings → Actions → General → Workflow permissions**, selecciona **Read and write permissions** y guarda.
5. Ve a **Actions → Actualizar EPG → Run workflow** para iniciar la primera generación.
6. Abre la ejecución y revisa los registros. Debe terminar correctamente y crear:
   - `public/guide.xml`
   - `public/guide.xml.gz`
7. Cuando el repositorio ya tenga esos archivos, copia la URL pública de `guide.xml.gz`. Para un repositorio `USUARIO/arvio-epg`, la URL será:
   `https://raw.githubusercontent.com/USUARIO/arvio-epg/main/public/guide.xml.gz`
8. En ARVIO, entra en **Settings → TV**, edita la conexión M3U y pega esa dirección en el campo **EPG XMLTV URL**. Guarda y actualiza la guía.

## Actualización automática
El workflow se ejecuta diariamente a las 08:00 UTC (03:00 en Colombia). También puedes ejecutarlo manualmente desde **Actions → Actualizar EPG → Run workflow**.

## Qué se comprobó y qué no
- Los 96 `tvg-id` únicos de la M3U aparecen en al menos uno de los archivos `*.channels.xml` de iptv-org/epg consultados.
- Las fuentes revisadas incluyen `siba.com.co`, `mi.tv` (archivos de Colombia, Chile, Argentina, México, Perú y Guatemala), `gatotv.com`, `directv.com.uy`, `directv.com.ar` y `reportv.com.ar`.
- Esto confirma que iptv-org tiene una definición de canal para esos IDs; **no garantiza todavía que cada grabador responda ni que todos los programas se descarguen**. La primera ejecución de Actions es la prueba real.
- Algunos nombres de origen son distintos de los nombres de la lista (por ejemplo, canales renombrados). Revisa los logs y luego comprueba en ARVIO los canales principales.
- Los 140 elementos sin `tvg-id` se dejaron fuera deliberadamente; no se inventaron identificadores ni se modificó la M3U.

## Comando utilizado
El proyecto iptv-org documenta la generación mediante una lista personalizada:
`npm run grab --- --channels=custom.channels.xml`
Este workflow añade las rutas de salida y la compresión gzip para que ARVIO pueda leer la guía.

Proyecto fuente: https://github.com/iptv-org/epg
Documentación: https://github.com/iptv-org/epg/blob/master/README.md
