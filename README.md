# MiCurso v0.1 — prototipo local
Requiere Node.js 20+. Ejecutar `npm install`, `npm run dev`. Para producción: `npm run build` y `npm run preview`; publicar dist en hosting HTTPS (Vercel: preset Vite). La instalación PWA depende del navegador; service worker solo en producción.

Incluye cursos locales, agenda mensual por listado, importación básica ICS, encuestas con voto local, recaudación simulada, enlaces y persistencia local. No usar con datos reales: no existe autenticación ni sincronización, permisos, invitaciones, comprobantes ni push. El importador no expande recurrencias ni convierte zonas horarias. Los aportes son acumulados locales, no pagos. El service worker guarda recursos visitados para acceso offline básico.

Siguiente fase: Supabase Auth Google, tablas y políticas RLS por membresía, invitaciones seguras, votos únicos por usuario, aportes privados, almacenamiento protegido, notificaciones y pruebas de seguridad. Tailwind no se utiliza aún; CSS propio para simplificar el prototipo.

## Vercel
Subir el contenido de esta carpeta a un repositorio GitHub. En Vercel, Add New Project, importar el repositorio y elegir Vite. Build: npm run build; Output: dist. Deploy. No requiere variables de entorno para esta demo. Los datos siguen siendo locales.

## v0.3
Administración del curso, cambio de nombre conservando registros, enlace WhatsApp y código de invitación local. El código no permite unirse desde otros dispositivos hasta integrar Supabase.
