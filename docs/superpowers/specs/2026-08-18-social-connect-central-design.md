# Social Connect Central — Diseño

**Fecha:** 2026-08-18
**Estado:** Aprobado para plan de implementación

## 1. Contexto y problema

Existe un plugin de WordPress ("Social Connect Pro", `social-connect-pro/`) probado actualmente en un solo sitio (`minfindev.wpenginepowered.com`). Permite configurar, por pestaña, la visualización de redes sociales (Widget Flotante, WhatsApp, Facebook, Instagram, YouTube, X/Twitter, LinkedIn) pegando IDs de posts o credenciales.

El MINFIN tiene **25 portales de WordPress**. Instalar y mantener el plugin en cada uno implicaría repetir la misma configuración 25 veces y volver a repetirla cada vez que cambie un post o credencial.

## 2. Objetivo

Reemplazar el modelo "plugin por sitio" por una **aplicación central** (Angular + Postgres, desplegada en OpenShift) que:

- Centraliza la configuración de redes sociales en un solo lugar.
- Sirve el feed y el widget flotante a los 25 portales vía un embed liviano (sin plugin de WordPress).
- Permite que cada página elija qué redes mostrar, usando la misma fuente de datos central.

## 3. Alcance

**Dentro de alcance:**
- Panel admin (Angular) para gestionar config de las 6 redes + widget flotante.
- API pública (NestJS + Postgres) que sirve el feed y el widget.
- Script de embed (`embed.js`, JS vanilla) que los 25 portales insertan una vez.
- Jobs programados para jalar posts automáticamente de Facebook, Instagram, YouTube y LinkedIn.
- X/Twitter: carga manual de IDs (igual que hoy), embebido con el widget oficial de X (gratis).
- Widget flotante rediseñado (botón dorado institucional + abanico de redes), configurable.
- Despliegue en OpenShift, imágenes publicadas a OS Nexus.

**Fuera de alcance (por ahora):**
- Migrar contenido histórico del plugin actual.
- Analítica/estadísticas de clics del widget.
- Multi-tenant real (múltiples ministerios/organizaciones): se construye para un solo feed institucional (MINFIN), no por-sitio.
- Autenticación SSO institucional para el panel admin (se define en el plan de implementación con algo simple, ej. login propio).

## 4. Decisiones clave (de la conversación)

- **Un solo feed institucional**: los 25 portales muestran el mismo contenido (no hay config por sitio). [confirmado por el usuario]
- **X/Twitter sigue siendo manual** (pegar URL/ID), porque la API de pago es cara. El resto de redes se jalan automático vía sus APIs oficiales.
- **Credenciales developer** de Meta (Facebook/Instagram), Google (YouTube) y LinkedIn **no existen todavía** — hay que crearlas como parte del proyecto.
- **Sin plugin de WordPress**: la integración es un snippet de embed (`<div>` + `<script>`), no un plugin instalado en cada sitio.
- **Selección de redes por página**: cada `<div class="minfin-social" data-network="...">` en una página pide solo esa red; una misma página puede tener varios divs para combinar redes. La config central no cambia — solo qué se pinta en cada página.
- **Infraestructura**: OpenShift para los despliegues; imágenes Docker publicadas a OS Nexus (registry interno).
- **Widget flotante**: se mantiene como funcionalidad (igual que en el plugin actual), con un rediseño visual aprobado — ver mockup en Artifact "Widget Flotante MINFIN" (botón circular dorado, abanico de íconos con color de marca por red, posición/redes configurables desde el admin).

## 5. Arquitectura

### 5.1 Componentes

| Componente | Tecnología | Descripción |
|---|---|---|
| `social-connect-api` | NestJS + Postgres (TypeORM/Prisma) | Guarda config y credenciales, expone `/api/feed`, corre los jobs de sincronización, sirve `embed.js` |
| `social-connect-admin` | Angular (build servido por nginx) | Panel privado donde se administra config de las 6 redes, IDs de tweets, credenciales, y el widget flotante |
| `embed.js` | JS vanilla, sin dependencias | Servido por la API; buscado por los 25 portales; lee los `div.minfin-social` de la página y pinta feed + widget |
| Postgres | Managed o Deployment+PVC en OpenShift | Persistencia de config, IDs y cache de posts |

### 5.2 Flujo de datos

1. Admin carga config en el panel Angular → se guarda vía API en Postgres.
2. Para Facebook/Instagram/YouTube/LinkedIn: un job programado (cron dentro del backend) llama a la API oficial de cada red con las credenciales guardadas, y cachea los posts recientes en `cached_posts`.
3. Para X/Twitter: no hay job; los IDs pegados a mano se guardan tal cual y se embeben con el widget oficial de X en el cliente.
4. Un portal WordPress carga `embed.js`. El script busca todos los `div.minfin-social[data-network]` en la página, y por cada uno hace `GET /api/feed?network=<red>`.
5. La API responde con el HTML/datos ya armados (desde cache o config), el script los pinta en el div correspondiente.
6. El widget flotante se pinta una sola vez por página (no depende de los divs), leyendo `GET /api/widget-config`.

### 5.3 Modelo de datos (Postgres)

- `networks` — red, habilitada, tipo de credencial, última sincronización.
- `network_credentials` — tokens/claves por red (cifradas en reposo).
- `tweet_ids` — id o url pegado, orden, activo.
- `cached_posts` — red, post_id, contenido/HTML de embed, fetched_at, activo.
- `floating_widget_config` — redes activas, posición (izq/der), color del botón, enlaces de destino por red.
- `admin_users` — usuarios del panel admin.

### 5.4 Snippet de integración (por portal, una sola vez)

```html
<div class="minfin-social" data-network="facebook"></div>
<div class="minfin-social" data-network="instagram"></div>
<script src="https://social.minfin.gob.gt/embed.js" defer></script>
```

El widget flotante se incluye automáticamente al cargar `embed.js` (no requiere div propio), salvo que se quiera desactivar por página con `data-widget="off"` en el `<script>`.

### 5.5 Despliegue (OpenShift)

- Dos imágenes Docker (`social-connect-api`, `social-connect-admin`) construidas y publicadas a **OS Nexus**.
- Deployments separados en OpenShift para API y Admin; Postgres como Deployment+PVC (o instancia gestionada existente, a confirmar en el plan).
- Rutas sugeridas: `admin.social.minfin.gob.gt` (panel, requiere login) y `social.minfin.gob.gt` (API pública + `embed.js`), ambas vía Route de OpenShift.
- `embed.js` se sirve como archivo estático desde la misma API para tener una sola URL pública que distribuir a los 25 portales.

## 6. Diseño visual del widget flotante

Ver Artifact publicado "Widget Flotante MINFIN" (aprobado por el usuario 2026-08-18):
- Botón circular dorado (`#C9A227`) en esquina inferior derecha, con pulso sutil.
- Al hacer clic despliega en abanico vertical los íconos de las redes activas, cada uno con su color de marca real (WhatsApp verde, Facebook azul, Instagram degradado, YouTube rojo, X negro, LinkedIn azul).
- Etiqueta de texto junto a cada ícono.
- Configurable desde el panel admin: redes visibles, posición, color del botón, enlaces.
- Mismo componente para los 25 portales — no requiere cambios de código por sitio.

## 7. Testing

- API: pruebas unitarias de los servicios de sync por red (mockeando las APIs externas) y de los endpoints `/api/feed` y `/api/widget-config`.
- `embed.js`: pruebas manuales/E2E ligeras cargándolo en una página HTML de prueba con distintas combinaciones de `data-network`.
- Panel admin: pruebas de los formularios de config (guardar credenciales, IDs de tweets, config del widget).
- Verificación manual en al menos un portal real antes de distribuir el snippet a los 25.

## 8. Riesgos / pendientes para el plan de implementación

- Crear las apps developer y credenciales en Meta, Google (YouTube Data API) y LinkedIn — puede tomar tiempo de aprobación (especialmente Meta e Instagram, que requieren revisión de la app).
- LinkedIn tiene APIs de posts restringidas a partners para muchos casos de uso — validar en el plan si el acceso que se puede obtener alcanza para leer posts de la página institucional.
- Definir mecanismo de autenticación del panel admin (login propio simple vs. algo más robusto) — no se decidió en esta conversación.
- Confirmar si ya existe una instancia de Postgres gestionada para reusar en OpenShift o si se provisiona una nueva.
- Cifrado en reposo de `network_credentials` — usar secrets de OpenShift en vez de guardar tokens planos en la tabla.
