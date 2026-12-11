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

**Extensión de Chrome.** Hoy es un prototipo en `extension/chrome` del repositorio de Doppler: el usuario pega la URL del PAC y sus credenciales, y la extensión las guarda. No es la versión definitiva.

**Extensión definitiva (diseño).** La extensión se autentica contra Veilgate, no contra un nodo:
1. El usuario inicia sesión en Veilgate desde la extensión.
2. Veilgate responde con un token de sesión de corta duración, y con el nodo asignado según la región del cliente.
3. La extensión aplica el PAC de ese nodo, y el login del proxy usa el token, no la contraseña guardada.
4. El token se renueva y se revoca al cerrar sesión o al cambiar la contraseña, lo que resuelve la caché de credenciales de Chrome.

Así el usuario no escribe la URL del PAC ni guarda una contraseña en claro, y el servicio decide a qué región y nodo se conecta cada cuenta. Firefox usaría la misma lógica, con su propia extensión; hoy no existe.

**Datos.** D1 para empezar. Si el modelo crece, se puede migrar a Postgres con Hyperdrive sin cambiar la API.

### Decisiones tomadas

- **Nodos en AWS por ahora.** Algunos sitios bloquean las IPs de centros de datos, incluidas las de AWS. Lo anunciamos en el landing, y no prometemos acceso a ningún sitio concreto.
- **Internet residencial más adelante.** Solo se usan líneas contratadas a nombre de la empresa. No se usan equipos de terceros como salidas sin su consentimiento explícito.
- **Reembolso de 30 días.** Reembolso completo si el cliente lo pide dentro de los primeros 30 días desde la compra. Después del plazo no hay reembolso, salvo que se decida caso por caso. No se devuelve dinero por sitios concretos que bloqueen la IP fuera de ese plazo.

- **Protocolo de la VPN: CONNECT-UDP (RFC 9298, MASQUE) sobre HTTP/3.** Es el protocolo elegido para llevar UDP a través de los nodos, y se monta sobre QUIC. WireGuard queda descartado como protocolo de datos para el proxy: el plano de control (cuentas, dispositivos, IPs y configuración) se diseña igual con cualquier túnel. Ver "Requisitos de CONNECT-UDP".

### Requisitos de CONNECT-UDP

CONNECT-UDP viaja sobre HTTP/3 (QUIC), no sobre TCP. Estos son los cambios que implica:

- **Puerto:** UDP 443 abierto en cada nodo, en el grupo de seguridad de AWS y en el firewall del host. Los puertos actuales de Doppler no cambian: TCP 5000 (HTTP CONNECT), TCP 5443 (TLS y PAC), TCP 5444 (sincronización). El nodo necesita además salida UDP libre hacia internet.
- **Certificado:** QUIC exige TLS 1.3 con un certificado válido para el nombre del nodo. Por eso el ACME de la sección de certificados es obligatorio para este modo, no opcional.
- **Doppler:** hoy no habla HTTP/3 ni CONNECT-UDP. Hay que agregar un listener QUIC y el manejo de la petición `:protocol: connect-udp`. Revisar primero las librerías Go (quic-go y, si encaja, masque-go), comprobando su estado y licencia.
- **Autenticación:** la petición CONNECT-UDP lleva las credenciales en `Proxy-Authorization`, igual que el CONNECT actual, y la ACL se aplica por destino y puerto.
- **Cliente:** un navegador no usa CONNECT-UDP como proxy para todo su tráfico, así que la VPN necesita un cliente nativo (Linux primero), no la extensión. Este cliente también tiene que decidir cómo captura el tráfico del equipo: con CONNECT-UDP solo se transporta UDP hacia destinos concretos; para todo el tráfico IP hace falta CONNECT-IP (RFC 9484) y una interfaz TUN.
- **Límite de la ruta:** si una red bloquea QUIC o el puerto UDP 443, el cliente no puede conectarse. No hay un respaldo sobre TCP en esta decisión; si se necesita, habrá que decidirlo aparte.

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
- [x] Landing en inglés con secciones, diagrama y gráficos de la prueba de carga
- [x] Política de reembolso de 30 días (decidida, ver arriba)

### Web
- [ ] Página de precios
- [ ] Login y registro (proveedor por decidir)
- [ ] Panel del cliente: estado de la conexión, URL del PAC, credenciales
- [ ] Cambio de contraseña y cierre de sesiones
- [ ] Páginas legales: términos, privacidad, y la política de reembolso de 30 días
- [ ] Aviso en el landing: algunos sitios pueden bloquear el tráfico de centros de datos
- [ ] Precios: decidir precio mensual y anual, con el costo real por cliente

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
- [ ] UDP 443 abierto en el grupo de seguridad y en el firewall del nodo, con salida UDP
- [ ] Doppler: listener HTTP/3 (QUIC) y CONNECT-UDP, con pruebas en contenedor
- [ ] Decidir si la VPN de Linux necesita CONNECT-IP además de CONNECT-UDP

### Cliente VPN (Linux)
- [ ] Cliente nativo que habla HTTP/3 con CONNECT-UDP, con login por nodo
- [ ] Prueba en contenedor: TCP y UDP salen por el nodo, y el DNS no sale por la interfaz física

### Extensión de Chrome
- [ ] Extensión definitiva: login contra Veilgate, token de sesión y nodo asignado por región (reemplaza al prototipo)
- [ ] Cifrar la contraseña guardada, o no guardarla (el diseño definitivo no la guarda)
- [ ] Resolver la caché de credenciales del proxy al cambiar la contraseña (el diseño definitivo usa tokens revocables)
- [ ] Preparar la publicación en la Chrome Web Store
- [x] Extensión para Firefox (`doppler/extension/firefox`): pasa las pruebas automatizadas de `test/containers/run.sh` (checks 10a y 10b), con Firefox ESR en un contenedor. Falta validarla en un Firefox real, y `web-ext lint`.
- [ ] Firefox: el usuario debe permitir la extensión en ventanas privadas (`about:addons` → Veilgate → "Ejecutar en ventanas privadas"). Sin ese permiso, Firefox no deja que la extensión cambie el proxy. Hay que explicarlo en la guía de instalación; no hay forma de evitarlo sin el permiso.

### Operación
- [ ] Dominio `veilgate.onnasoft.us` en Cloudflare
- [ ] Despliegue del Worker
- [ ] Respaldos de D1 y de las claves de firma
- [ ] Política de logs: qué se guarda y por cuánto tiempo
