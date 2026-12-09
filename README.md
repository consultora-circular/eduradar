# eduradar.cl · prototipo en Ghost

Ghost 6 local en Docker, con el tema `eduradar` y las rutas de la arquitectura. Sirve para desarrollar el sitio en tu Mac y mostrarlo antes de contratar Magic Pages.

## Contenido

| Archivo | Para qué |
| --- | --- |
| `docker-compose.yml` | Ghost 6 con SQLite y Mailpit para ver los correos de prueba |
| `routes.yaml` | Colecciones `/newsletter/`, `/abc/`, `/repositorio/`, `/talks/` y temas en `/tema/` |
| `theme/` | Tema `eduradar`, montado directo en Ghost: lo que cambies se ve al recargar |
| `theme/assets/css/vendor/pico.min.css` | Pico CSS 2.1.1, base de estilos (licencia MIT) |
| `theme/assets/css/eduradar.css` | Tokens de la marca y componentes de Eduradar sobre Pico |
| `eduradar-theme.zip` | El mismo tema comprimido, para subirlo a otro Ghost |

El tema pasa `gscan`, el validador oficial, sin errores para Ghost 6.x.

## 1. Levantar Ghost en tu Mac

Requiere Docker Desktop.

```bash
cp .env.example .env
docker compose up -d
```

- Sitio: http://localhost:2368
- Administración: http://localhost:2368/ghost (crea la cuenta de administrador)
- Correos de prueba: http://localhost:8025

## 2. Configurar el sitio (una vez)

1. **Activar el tema:** Settings → Design & branding → Change theme → Installed → `eduradar` → Activate.
2. **Crear los tags de las colecciones** antes de subir las rutas, porque `routes.yaml` los usa como datos. En Tags → New tag, con estos slugs:
   `edicion` (Newsletter), `abc` (Eduradar ABC), `repositorio` (Repositorio), `talks` (Eduradar Talks).
   Agrega una descripción a cada uno: aparece como bajada en su página.
3. **Crear los cinco temas** como tags públicos: `ia`, `datos`, `ciberseguridad`, `plataformas`, `gestion-digital`.
4. **Subir las rutas:** Settings → Labs → Routes → Upload routes file → `routes.yaml`.
5. **Menú principal** (Settings → Navigation → Primary): Newsletter `/newsletter/`, Temas, ABC `/abc/`, Talks `/talks/`, Formación `/formacion/`.
   **Menú secundario:** Quiénes somos, Principios, Empleos, Agenda, Patrocinio.
6. **Páginas:** crea las páginas con los slugs `formacion`, `top-10`, `circulo`, `quienes-somos`, `principios`, `empleos`, `agenda`, `patrocinio`. Las de `formacion` y `top-10` toman su plantilla propia de forma automática.

## 3. Cómo se publica cada producto

| Producto | Tipo | Tag primario (el primero) | Otros tags |
| --- | --- | --- | --- |
| Edición del newsletter | Post, publicar y enviar | `edicion` | Temas de la edición |
| Letra del ABC | Post, título "A de agentes de IA" | `abc` | `abc-2027`, tema |
| Recurso del Repositorio | Post | `repositorio` | Tipo (`informe`, `guia`, `grabacion`), tema |
| Charla | Post con el registro embebido | `talks` | Tema |

Tags internos (empiezan con `#`, no se muestran): `#destacado` lleva el post a la portada; `#patrocinado` agrega la etiqueta "Contenido patrocinado".

## 4. Mostrar el prototipo

**Para una reunión puntual: túnel desde tu Mac.** Funciona solo mientras tu Mac está encendido y el comando corriendo.

```bash
brew install cloudflared
cloudflared tunnel --url http://localhost:2368
```

Copia la URL `https://….trycloudflare.com` que entrega, ponla en `.env` como `GHOST_URL` y ejecuta `docker compose up -d` otra vez. Ghost necesita conocer su URL pública; si no, los enlaces apuntan a `localhost`. La URL cambia cada vez que abres el túnel.

**Para que Daniel lo revise cuando quiera: un Ghost en línea barato.**
PikaPods ofrece Ghost desde USD 3,30 al mes, con cobro por hora. En ese Ghost:

1. Sube `eduradar-theme.zip` (Settings → Design → Change theme → Upload).
2. Crea los tags (paso 2) y sube `routes.yaml`.
3. Importa el contenido desde tu local: en tu Ghost local, Settings → Import/Export → Export; en el otro, Import.

Las imágenes no viajan en el JSON exportado: súbelas de nuevo o usa imágenes de ejemplo en el prototipo.

**Al final: prueba de 14 días de Magic Pages** con los mismos tres pasos, para confirmar que acepta `routes.yaml` antes de contratar.

## 5. Pasar a producción

El mismo procedimiento del punto 4 en la cuenta definitiva de Magic Pages, más:

- Conectar el dominio eduradar.cl (DNS en NIC Chile).
- Exportar e importar los miembros en CSV, si ya hay suscriptores de prueba que deban quedarse.
- Revisar la configuración de newsletter (remitente, pie, diseño) en Settings → Newsletters.

## Capa visual

El tema usa [Pico CSS](https://picocss.com) como base: da estilo a los elementos HTML nativos (títulos, formularios, botones, tablas, `<article>` como tarjeta), así que el contenido que sale del editor de Ghost se ve bien sin clases extra.

`eduradar.css` tiene tres partes:

1. **Tokens** (`--ed-*`): colores, tipografías, ancho de lectura y radio. Cuando exista el manual de marca, se cambian solo aquí.
2. **Variables de Pico** (`--pico-*`) alimentadas con esos tokens, para que botones, enlaces y formularios tomen la marca.
3. **Componentes propios**: antetítulo, bloque de suscripción, tarjeta de post, grilla del ABC, chips de tema, etiqueta de patrocinado.

Convenciones de Pico que usan las plantillas: `.container` para el ancho de página, `role="button"` para enlaces con forma de botón, `.outline` y `.secondary` como variantes, `<fieldset role="group">` para campos en línea y `<hgroup>` para título con bajada. Documentación: https://picocss.com/docs

El sitio queda fijo en modo claro (`data-theme="light"`). El modo oscuro se puede activar después definiendo los tokens para `[data-theme=dark]`.

## Pendientes del tema

- Logo, tipografías y colores definitivos (hoy usa el azul de la propuesta y fuentes del sistema).
- Pedir tipo de institución y perfil en la suscripción para las etiquetas de segmentación.
- Plantilla de edición con las secciones fijas del newsletter.
- Estilos de los embeds de la encuesta y del registro a Talks.
