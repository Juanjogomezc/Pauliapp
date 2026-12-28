# Pauliapp · Camino de recuerdos

Aplicación estática independiente publicada con GitHub Pages. Usa un proyecto Supabase exclusivo de Pauliapp para autenticación, base de datos y fotos compartidas.

## Enlaces
- Página pública: https://juanjogomezc.github.io/Pauliapp/
- Administración: https://juanjogomezc.github.io/Pauliapp/admin.html

## Funciones
- Seis cofres en una aventura pixel-art adaptable a móviles y computadores.
- La página pública solo permite descubrir los recuerdos.
- Panel privado para iniciar sesión, cargar, reemplazar y eliminar fotos y editar títulos.
- Fotos HEIC/HEIF de iPhone convertidas a JPEG en el navegador; también JPG, PNG y WEBP.
- Fotos y títulos compartidos entre dispositivos.

## Configuración obligatoria del backend
GitHub Pages no incluye backend privado. Para habilitar el inicio de sesión y el almacenamiento compartido, crea un proyecto nuevo en Supabase exclusivamente para Pauliapp. No reutilices Firebase ni servicios de Mercado Norte Sur.

1. Crea un proyecto en https://supabase.com/dashboard.
2. En Project Settings → API, copia Project URL y la clave anon/publishable. Nunca uses la clave service_role.
3. Edita config.js en este repositorio y reemplaza TU_SUPABASE_PROJECT_URL y TU_SUPABASE_ANON_OR_PUBLISHABLE_KEY.
4. En SQL Editor, ejecuta todo el archivo supabase-setup.sql.
5. En Authentication → Providers → Email, deja Email habilitado.
6. En Authentication → Users, crea/invita tu usuario administrador con el correo y contraseña que usarás.
7. En SQL Editor, autoriza solo esa cuenta (reemplaza el correo):

    insert into public.admin_users (user_id)
    select id from auth.users where email = 'TU_CORREO_ADMIN'
    on conflict (user_id) do nothing;

8. Desactiva el registro público de usuarios en Authentication → Settings / Auth configuration.
9. Abre admin.html e inicia sesión. Carga los recuerdos y pulsa Guardar.

## Seguridad
- La clave anon/publishable es pública por diseño; RLS limita las escrituras a usuarios cuyo UUID está en admin_users.
- No publiques nunca una clave service_role.
- Las fotos del bucket son públicas para que la persona destinataria pueda verlas mediante el enlace; solo el administrador autorizado puede subir, cambiar o borrar.
- El sitio público no contiene controles de administración.

## Publicación
GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root).
