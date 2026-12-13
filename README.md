# CAFÉ/9 · Menú digital administrable

- **Menú público:** `/` (index.html). Lee productos y categorías activos desde Supabase en cada visita.
- **Panel administrativo:** `/admin` (admin/index.html). Inicio de sesión con Supabase Auth.
- Carpeta `img/`: fotos originales del menú (las nuevas se guardan en Supabase Storage, bucket `menu-photos`).
- `admin/supabase.js`: librería oficial supabase-js 2.120.0 incluida en el sitio (sin CDN).

## Subir a GitHub (Vercel despliega solo)
Sube TODO el contenido de esta carpeta al repositorio `unixproweb/coffemenu` (index.html, admin/, img/, README.md), reemplazando index.html.

## Primer acceso
1. Abre `https://coffemenu-beta.vercel.app/admin` → pestaña **Crear cuenta** → correo y contraseña (8+ caracteres).
2. Si Supabase pide confirmar correo, confírmalo y entra con **Entrar**.
3. Verás «Configura el primer administrador» → botón **Activar como administrador**. Solo el primer usuario puede hacerlo; después se cierra solo.
4. Recomendado: en Supabase → Authentication → Providers/Sign In, desactiva «Allow new users to sign up» cuando ya tengas tu cuenta.

## Sigue en el código del sitio (index.html)
- `WHATSAPP` (número de pedidos) y `ESPECIAL` (especial del día).
