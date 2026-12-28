# Pauliapp · Camino de recuerdos

Sitio web estático e independiente. No usa Supabase, Firebase, bases de datos, cuentas ni servidores.

## Enlaces
- Página pública: https://juanjogomezc.github.io/Pauliapp/
- Panel para preparar fotos: https://juanjogomezc.github.io/Pauliapp/admin.html

## Cómo cargar los seis recuerdos
1. Abre el panel de administración.
2. Selecciona hasta seis fotos y escribe sus títulos.
3. Pulsa **Preparar paquete para publicar**. El panel convierte fotos HEIC/HEIF a JPEG y descarga un ZIP.
4. Descomprime el ZIP.
5. En GitHub, abre este repositorio y pulsa **Add file → Upload files**.
6. Sube el archivo recuerdos.json y la carpeta fotos completa a la raíz del repositorio.
7. Pulsa **Commit changes**. GitHub Pages actualizará el sitio y los recuerdos se verán desde cualquier dispositivo.

El panel no necesita contraseña ni almacena las fotos en un servidor. El paquete ZIP incluye un archivo LEEME.txt con las instrucciones de publicación.

## Actualizar recuerdos
Vuelve a preparar un paquete y reemplaza recuerdos.json y las imágenes correspondientes en GitHub. No elimines fotos que todavía estén referenciadas en recuerdos.json.

## Publicación
GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root).
