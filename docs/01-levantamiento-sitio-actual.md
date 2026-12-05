# Levantamiento del sitio actual – Distribuciones La 14

- **URL:** https://distribucionesla14.com/
- **Fecha del levantamiento:** 5 de diciembre de 2026
- **Empresa:** Distribuciones la 14 C&R ZOMAC SAS
- **Desarrollado por (según el pie de página):** Solutec M&Y (https://solutecmy.com/)

---

## 1. Resumen

Es un sitio web **estático** (archivos HTML, CSS y JavaScript) alojado en un servidor **LiteSpeed**.
Está hecho a partir de una plantilla gratuita de BootstrapMade (**"Butterfly Bootstrap Template"**).
No tiene base de datos ni panel de administración: el contenido se cambia editando los archivos HTML.

Funciona como página institucional: presenta la empresa, sus servicios, su marca propia, los convenios,
las vacantes y los datos de contacto. **Ninguno de los formularios guarda ni envía información** (ver sección 6).

## 2. Datos de la empresa que muestra el sitio

| Dato | Valor |
|---|---|
| Razón social | Distribuciones la 14 C&R ZOMAC SAS |
| Lema | "Aliado estratégico para comercios, tiendas y empresas de la región." |
| Dirección | Carrera 14 #17-56, Florencia – Caquetá, 180001, Colombia |
| Teléfono | +57 320 471 9078 |
| WhatsApp (botón flotante) | +57 314 306 5021 |
| Correo | contacto@distribucionesla14.com |
| Facebook | https://web.facebook.com/distribucioneslacatorce |
| Instagram | https://www.instagram.com/distribucioneslacatorce/ |
| TikTok | https://www.tiktok.com/@distribuciones_la_14 |

**Cifras (contadores animados de la portada):** 2.323 clientes · 25 años · 4 sedes · 64 empleados.

**Descripción:** comercialización y distribución de productos de alta calidad para comercios, restaurantes,
hoteles y otros negocios del sector alimenticio. Pilares: experiencia y confianza, atención personalizada,
cobertura y cumplimiento (zonas urbanas y periféricas).

## 3. Mapa del sitio

```
index.html (Inicio – página de una sola columna con secciones)
├── #hero       Inicio (botones "Afiliarme" y "Nuestros servicios")
├── #about      Acerca de (texto + video assets/video/about.mp4 + contadores)
├── #services   Servicios
├── #portfolio  Catálogo "Marca Propia" (filtros: Todo / Granos / Abarrotes)
├── Clientes / marcas (carrusel de logos)
├── Testimonios (texto de relleno de la plantilla)
├── Galería
├── #contact    Contacto (formulario)
└── Menú "Convenios" (desplegable)
    ├── coomeva.html        Convenio Coomeva
    ├── croissant.html      Convenio Croissant
    ├── redimu.html         Convenio REDIMU
    ├── hojasdevida.html    Banco de Hojas de vida
    ├── redla14.html        Red La 14 (afiliación por WhatsApp)
    └── vacantes.html       Vacantes disponibles
intranet.html               Intranet (acceso con código de funcionario)
service-details.html        Página de la plantilla SIN personalizar
portfolio-details.html      NO EXISTE (error 404)
```

## 4. Contenido por sección y página

### 4.1 Servicios (index.html#services)
| Servicio | Descripción |
|---|---|
| Distribuidora | Abastecimiento de productos para comercios y empresas, buenos precios y entrega oportuna. |
| Autoservicio | Autoservicio con amplia variedad de productos para el día a día. |
| TaT (tienda a tienda) | Atención directa a tiendas y pequeños negocios, surtido constante. |
| Periferia | Cobertura en zonas urbanas y rurales. |
| Convenios | Alianzas con empresas e instituciones con condiciones especiales. |
| Tienda Online | "Próximamente". Aún no existe. |

### 4.2 Catálogo – Marca Propia "la 14"
Lema: *"Apoyar lo nuestro cuida tu bolsillo y te alimenta mejor"*.
Productos: Arroz, Arveja verde, Fríjol Nima, Lenteja, Azúcar, Café, Maíz pira y Maíz trillado.
No muestra precios, presentaciones (peso) ni disponibilidad.

### 4.3 Marcas que distribuye (carrusel de logos)
Azulk, Chocolisto, Corona, Doria, Jet, Noel, Pietrán, La Ranchera, Roa, Saltín Noel, Sello Rojo y Zenú.

### 4.4 Galería
Fotos de eventos y campañas: Apollo, Día contra el cáncer, Día del tendero, "Precios que enamoran",
Motos, Ganadores, Independencia y Día de la mujer.

### 4.5 Convenios
- **Coomeva:** "En etapa de diálogo". Solo un texto que dice que se publicará la información cuando se formalice.
- **Croissant:** panadería premium. Suministro de insumos, apoyo en fechas especiales y colaboración publicitaria. Tiene galería de 5 fotos.
- **REDIMU:** convenio social para población vulnerable. Carnetización, descuentos y precios preferenciales.
  Tiene un formulario "Consultar beneficio" (número de documento + código de carnet).

### 4.6 Red La 14 (redla14.html)
Registro para recibir promociones y novedades por WhatsApp. Pide nombres, apellidos, número de WhatsApp y dirección.
Dice que se enviará un código de verificación por WhatsApp.

### 4.7 Vacantes (vacantes.html)
| Cargo | Zona | Estado |
|---|---|---|
| Auxiliar de Bodega | Florencia, Caquetá | Activa |
| Conductor | Florencia y periferia | Activa (la descripción es la misma del vendedor: error de texto) |
| Vendedor TaT | Florencia y periferia | Activa |
| Ingeniero de Sistemas | Florencia | Cerrada |
| Auxiliar Administrativo | Florencia | Cerrada |

El botón "Postularme" lleva al Banco de Hojas de vida.

### 4.8 Banco de Hojas de vida (hojasdevida.html)
Campos: nombres*, apellidos*, número de documento*, teléfono*, correo*, cargo al que aspira*,
años de experiencia* (Sin experiencia / 1-2 / 3-5 / Más de 5), perfil profesional y archivo de hoja de vida (PDF, DOC, DOCX).
(* = obligatorio)

### 4.9 Intranet (intranet.html)
"Acceso restringido – Validación de funcionario". Un solo campo: código de funcionario.

## 5. Tecnología

| Elemento | Detalle |
|---|---|
| Tipo de sitio | HTML estático (sin CMS, sin base de datos) |
| Servidor | LiteSpeed (soporta HTTP/3) |
| Plantilla base | Butterfly – BootstrapMade |
| Framework CSS | Bootstrap 5 + Bootstrap Icons |
| Librerías JS | AOS (animaciones), GLightbox (galerías), PureCounter (contadores), Isotope + imagesLoaded (filtros del catálogo), Swiper (carruseles), PHP Email Form validate.js v3.11 |
| Fuentes | Google Fonts: Roboto y Jost |
| Backend | Solo `forms/contact.php`, que no funciona (ver hallazgos) |
| Última modificación de index.html | 17 de febrero de 2026 |
| SEO | Las etiquetas `description` y `keywords` están vacías. No hay `robots.txt` ni `sitemap.xml`. |

## 6. Cómo funcionan los formularios (estado real)

| Formulario | Página | ¿A dónde envía? | Estado |
|---|---|---|---|
| Contacto | index.html | `forms/contact.php` (POST) | **No funciona.** El servidor responde: *Unable to load the "PHP Email Form" Library!* |
| Hoja de vida | hojasdevida.html | Sin `action` | **No envía nada.** El archivo adjunto se pierde. |
| Red La 14 | redla14.html | Sin `action`, campos sin `name` | **No envía nada.** No existe el envío de código por WhatsApp. |
| Consultar beneficio REDIMU | redimu.html | Sin `action` | **No consulta nada.** Solo recarga la página. |
| Intranet | intranet.html | Sin `action` | **No valida nada.** Es solo una pantalla; no existe intranet detrás. |

Las personas que llenan estos formularios creen que enviaron su información, pero **se pierde**.
Esto es lo más urgente de resolver en el rediseño.
