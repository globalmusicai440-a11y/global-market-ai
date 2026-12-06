# Global Market AI — guía de instalación

## Qué incluye esta versión
Plataforma SaaS multinegocio con registro e inicio de sesión, espacios separados, CRM, campañas, tareas, asistente IA con historial, configuración del negocio, métricas, registro de actividad y panel administrativo restringido.

## Activación
1. Crear PostgreSQL en Render.
2. Crear el servicio web desde el repositorio.
3. Configurar `DATABASE_URL`, `AUTH_SECRET` (mínimo 32 caracteres), `AI_API_KEY`, `AI_BASE_URL`, `AI_MODEL`, `ADMIN_EMAILS` y `CRON_SECRET`.
4. Compilar con `npm install && npm run build`; iniciar con `npm run start`.
5. Verificar `/api/health`.
6. Registrar la cuenta propietaria y añadir su correo a `ADMIN_EMAILS` para habilitar métricas administrativas.

El esquema se inicializa automáticamente al primer acceso a la base de datos. La IA real necesita una clave válida. El gestor crea y programa campañas, pero no envía mensajes ni publica en redes sin conectar y autorizar los proveedores. La facturación de pago no está activada; no se realizan cargos. No se debe anunciar esas integraciones como operativas hasta completar sus credenciales y pruebas.
