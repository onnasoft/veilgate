# Veilgate

Acceso web protegido: los clientes configuran su navegador con una URL de PAC, su usuario y su contraseña, y su tráfico sale por los nodos de proxy gestionados.

Sitio: `veilgate.onnasoft.us` (pendiente de configurar en Cloudflare).

## Arquitectura

```
 Cliente
   │  navegador (extensión de Chrome o PAC manual)
   │
   ├── https://veilgate.onnasoft.us        ← web: landing, login, panel
   │        Astro en Cloudflare Workers
   │             │
   │             ├── API del plano de control (endpoints de Astro en Workers)
   │             │      cuentas, planes, nodos, configuraciones
   │             │             │
   │             │             ├── D1 (SQLite) ............ datos de la aplicación
   │             │             ├── Stripe ................. pagos y suscripciones
   │             │             └── proveedor de login ..... sesiones y 2FA
   │             │
   │             └── firma de configuraciones (Ed25519)
   │
   └── https://eu1.proxy.onnasoft.us:5443/proxy.pac   ← nodos de proxy
            Doppler en VPS, uno por región
                  │  réplicas sincronizadas desde el plano de control
                  ▼
            destinos en internet
```

### Componentes

**Web (Astro en Cloudflare).** Sitio público y panel del cliente, con Tailwind para los estilos. El adaptador de Cloudflare genera un Worker; las páginas que no necesitan datos se sirven estáticas y las rutas con datos son endpoints del servidor.

**Plano de control.** Los endpoints de Astro en Workers guardan clientes, planes y nodos, y generan las configuraciones que los nodos aplican. Las configuraciones se firman con Ed25519, de modo que un nodo solo acepta las que firma el plano de control. Es el mismo modelo que usa Doppler entre master y réplicas.

**Nodos de proxy (Doppler).** Doppler corre en VPS con IP pública, uno por región. Cada nodo es una réplica de la configuración del plano de control y aplica ACL, login y límites. Cada nodo tiene su propio nombre bajo `proxy.onnasoft.us` y su certificado público, para que el navegador confíe sin importar una CA propia.

**Extensión de Chrome.** Guarda la URL del PAC y las credenciales, y las aplica al navegador. Hoy vive en el repositorio de Doppler, en `extension/chrome`; se distribuirá aparte.

**Datos.** D1 para empezar. Si el modelo crece, se puede migrar a Postgres con Hyperdrive sin cambiar la API.

### Decisiones abiertas

- **Firma en Workers o en un nodo Go.** Workers no ejecuta Go. La firma Ed25519 se puede hacer con Web Crypto, pero el formato del snapshot de Doppler tiene que coincidir byte a byte con `internal/snapshot`. Otra opción es un servicio Go pequeño que firme, desplegado en un nodo.
- **Proveedor de login.** Clerk o Auth0, según el soporte de Workers y el precio.
- **Certificados de los nodos.** Doppler hoy no obtiene certificados públicos. Hace falta ACME (Let's Encrypt) en Doppler o un proceso externo que renueve los certificados.

## Comandos

| Comando | Acción |
| :-- | :-- |
| `npm install` | Instala dependencias |
| `npx astro dev --background` | Servidor de desarrollo en `localhost:4321`, en background (ver `AGENTS.md`) |
| `npx astro dev stop` | Detiene el servidor de desarrollo |
| `npm run build` | Genera el sitio en `./dist/` |
| `npm run preview` | Previsualiza el build |

## Lista de tareas

### Hecho
- [x] Proyecto Astro con la plantilla mínima
- [x] Tailwind con la integración de Vite
- [x] Layout base y página de inicio
- [x] Adaptador de Cloudflare

### Web
- [ ] Página de precios
- [ ] Login y registro (proveedor por decidir)
- [ ] Panel del cliente: estado de la conexión, URL del PAC, credenciales
- [ ] Cambio de contraseña y cierre de sesiones
- [ ] Páginas legales: términos, privacidad y política de reembolsos

### Plano de control
- [ ] Esquema de D1: clientes, planes, nodos, configuraciones
- [ ] Endpoints de gestión de clientes y planes
- [ ] Generación y firma de configuraciones (decidir antes la firma en Workers o en Go)
- [ ] Publicación de configuraciones a los nodos

### Pagos
- [ ] Stripe Checkout para suscripciones
- [ ] Webhooks de Stripe: alta, renovación, cancelación, impago
- [ ] Suspender el acceso al cancelar o al impagar

### Nodos de proxy
- [ ] Un VPS de prueba con Doppler como réplica
- [ ] Certificados públicos por nodo (ACME)
- [ ] Nombres `eu1.proxy.onnasoft.us` y un segundo nodo en otra región
- [ ] Monitoreo: métricas de Doppler y alertas de disponibilidad

### Extensión de Chrome
- [ ] Cifrar la contraseña guardada, o no guardarla
- [ ] Resolver la caché de credenciales del proxy al cambiar la contraseña
- [ ] Preparar la publicación en la Chrome Web Store

### Operación
- [ ] Dominio `veilgate.onnasoft.us` en Cloudflare
- [ ] Despliegue del Worker
- [ ] Respaldos de D1 y de las claves de firma
- [ ] Política de logs: qué se guarda y por cuánto tiempo
