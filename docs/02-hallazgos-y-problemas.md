# Hallazgos y problemas del sitio actual

Revisión del 5 de diciembre de 2026 sobre https://distribucionesla14.com/

## Prioridad ALTA (afectan clientes, candidatos o datos personales)

| # | Hallazgo | Dónde | Impacto |
|---|---|---|---|
| A1 | El formulario de contacto falla: `forms/contact.php` responde *Unable to load the "PHP Email Form" Library!* | index.html#contact | Los mensajes de clientes se pierden. |
| A2 | El formulario de hojas de vida no tiene destino (`action`) | hojasdevida.html | Las hojas de vida y datos de candidatos se pierden. |
| A3 | El registro a Red La 14 no envía datos ni código de WhatsApp (los campos no tienen `name`) | redla14.html | Promete una verificación que no existe. |
| A4 | La consulta de beneficio REDIMU no hace ninguna consulta | redimu.html | Beneficiarios no pueden validar su carnet. |
| A5 | La Intranet es solo una pantalla con un campo; no hay sistema de acceso real | intranet.html | Da falsa sensación de seguridad. |
| A6 | No hay política de tratamiento de datos (el enlace "Políticas de privacidad" va a `#`) y se piden datos personales (documento, teléfono, hoja de vida) | Pie de página / formularios | Incumplimiento de la Ley 1581 de 2012 (Habeas Data, Colombia). |

## Prioridad MEDIA (imagen y contenido)

| # | Hallazgo | Dónde |
|---|---|---|
| M1 | Testimonios con texto de relleno de la plantilla (Saul Goodman, Sara Wilsson, etc. en latín) | index.html |
| M2 | `service-details.html` es la página de la plantilla sin cambiar (Web Design, `contact@example.com`, +1 5589 55488 55, título "Butterfly Bootstrap Template") y está enlazada desde Periferia, Convenios y Tienda Online | service-details.html |
| M3 | `portfolio-details.html` no existe (404) y está enlazada desde el catálogo | index.html#portfolio |
| M4 | Faltan 5 imágenes de servicios (404): autoservicio, tat, periferia, convenios, tienda-online | assets/img/services/ |
| M5 | Servicios Distribuidora, Autoservicio y TaT enlazan a `#` (no llevan a ninguna parte) | index.html#services |
| M6 | La vacante "Conductor" tiene la descripción del "Vendedor TaT" | vacantes.html |
| M7 | Errores de ortografía: "Arverja", "Catalogo", "Galeria", "Azucar", "Cafe", "Maiz", "LLamanos", "Adminsitración", "Links Rapidos" | Varias |
| M8 | Dos números de teléfono distintos (320 471 9078 en contacto y 314 306 5021 en WhatsApp) sin explicar cuál es para qué | index.html |
| M9 | Las imágenes no tienen texto alternativo (`alt`) | Todo el sitio |
| M10 | La página Coomeva no tiene contenido real ("en etapa de diálogo") | coomeva.html |

## Prioridad BAJA (técnico / SEO)

| # | Hallazgo |
|---|---|
| B1 | Etiquetas `meta description` y `keywords` vacías. |
| B2 | No existen `robots.txt` ni `sitemap.xml` (404). |
| B3 | Advertencia de Swiper: no hay suficientes diapositivas para el modo "loop". |
| B4 | Catálogo sin precios, presentaciones ni forma de pedir. |
| B5 | Tienda Online anunciada como "Próximamente" sin fecha. |
| B6 | El sitio depende de editar HTML a mano para cualquier cambio (vacantes, galería, productos). |

## Recomendaciones para el rediseño

1. Conectar todos los formularios a un backend real (correo, base de datos o servicio de formularios) y mostrar mensajes reales de éxito/error.
2. Publicar la Política de Tratamiento de Datos y agregar casilla de autorización en cada formulario.
3. Eliminar o reemplazar todo el contenido de la plantilla (testimonios, service-details).
4. Crear páginas de detalle reales para cada servicio y cada producto de marca propia.
5. Definir si la Intranet será un sistema real (con usuarios y contraseñas) o retirarla.
6. Facilitar la edición de vacantes, catálogo y galería (por ejemplo un CMS o archivos de datos).
7. Mejorar SEO básico: metadatos, `sitemap.xml`, `robots.txt`, textos `alt`.
8. Corregir ortografía y unificar los datos de contacto.
