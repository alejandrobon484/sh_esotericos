# Estado del proyecto SH Esotéricos

Última actualización: 23 de noviembre de 2026.

## Objetivo

Construir un pseudo-marketplace estático para presentar el catálogo de SH Esotéricos. La web no procesa compras: cada producto conduce a una consulta directa con el vendedor.

## Decisiones actuales

- Arquitectura estática con HTML, CSS y JavaScript.
- No se utiliza todavía PrestaShop, Medusa, Shopify, una base de datos ni un sistema de pagos.
- `catalogo-productos.js` es la fuente única de datos del catálogo.
- Las imágenes publicables se almacenan dentro del proyecto en formato WebP.
- Los originales de alta resolución permanecen en `productos-originales/` y no se incluyen en Git ni en el despliegue.
- Los contactos están centralizados en `contacto.js`.
- La estética es provisional; la prioridad realizada hasta ahora ha sido la estructura y la funcionalidad.
- La identidad local incorpora un logotipo cuadrado negro y dorado, con sus variantes para cabecera, favicon, Apple Touch Icon y PWA en `assets/branding/`.
- `assets/characters/` contiene una primera propuesta reutilizable de Manu con fondo transparente, pendiente de aprobación antes de integrarla en escenas de la tienda.
- `index.html` ya contiene el nuevo catálogo y es la portada preparada para producción.
- La web anterior se conserva en `archivo/web-anterior/` y está excluida del despliegue mediante `.vercelignore`.
- El repositorio `alejandrobon484/sh_esotericos`, rama `main`, está conectado a Hostinger con implementación automática sobre la raíz `public_html`. Los nuevos pushes a `main` deben publicarse sin una carga manual de archivos.

## Catálogo cargado

| Sección | Productos |
| --- | ---: |
| Jabones | 20 |
| Kits | 8 |
| Objetos | 7 |
| Pirograbados | 16 |
| San Valentín | 4 |
| Tinturas | 17 |
| Tiradas | 8 |
| Trabajo de brujería | 7 |
| Velas | 29 |
| **Total visible** | **116** |

La revisión técnica confirma que no hay referencias de imagen ausentes.

El catálogo conserva 125 productos registrados. “Conjunto de runas nórdicas”, la antigua ficha agrupada “Tiradas de Tarot”, Carteles Dados de Insidious, Vaso Dados de Insidious y las cinco velas rituales Limpieza, Blanca, Lavanda, Ruda y Salud están marcados como ocultos y no se muestran ni se contabilizan entre los 116 productos visibles; sus fichas e imágenes se mantienen para una futura recuperación. La antigua tarjeta y el filtro principal de Réplicas permanecen ocultos en la portada.

“Dados de Insidious” se recuperó como producto visible dentro de Objetos, en la nueva subcategoría “Réplicas”. Sus imágenes continúan en `productos/replicas/dados-de-insidious/` para evitar mover o duplicar archivos publicables.

El producto “Jabón ritualizado Purifica” se retiró del catálogo el 13 de octubre de 2026. Sus archivos de imagen se conservan para una posible recuperación futura.

La categoría “Jabones” se divide en “Jabones naturales” y “Jabones ritualizados”. Actualmente contiene 14 jabones naturales —eucalipto, lavanda, menta, romero, ruda, tomillo, Alepo y caléndula, incluidas sus variantes de tamaño— y 6 jabones ritualizados. La ficha existente de eucalipto corresponde al formato grande, cuesta 8 € y muestra el sello “Grande”; la variante pequeña todavía no está disponible en el catálogo. El jabón de lavanda grande se separó de la galería de lavanda estándar para disponer de una ficha propia.

La categoría “Tinturas” se divide en 6 tinturas naturales —eucalipto, hierbabuena, lavanda, menta piperita, romero y vainilla— y 11 tinturas ritualizadas —adivinación, amor, dinero, espiritualidad, felicidad, lujuria, paz, protección, purificación, salud y valor—.

El 13 de octubre de 2026 se incorporó la primera tarifa facilitada por el cliente. Los 20 jabones muestran precio: 6 € para los formatos pequeños o estándar naturales, 8 € para los formatos grandes naturales y 12 € para los ritualizados. También se añadieron los precios confirmados de 8 tinturas —7 € las naturales indicadas y 15 € las ritualizadas indicadas— y de 10 referencias de velas: Búhos, Llaves, Sol, Luna y las seis velas de calavera. Los precios que no tienen todavía una correspondencia inequívoca con un producto del catálogo permanecen como “Consultar precio”.

Las variantes grandes de jabón mantienen la palabra “grande” en el título y muestran un sello circular rojo “GRANDE” superpuesto sobre la fotografía, tanto en las tarjetas del catálogo como en la ficha de detalle. Las variantes pequeñas de ruda y tomillo se presentan sin la palabra “chico”; sus correspondientes piezas cuadradas se identifican como grandes.

“Vela negra del corazón protegido | EDICIÓN LIMITADA” —anteriormente “Corazón entre manos”— y “Vela Ver infidelidad” pertenecen ahora a la categoría Velas, dentro de la subcategoría “Rituales”. Sus imágenes publicables se conservan respectivamente en `productos/kits/kit-corazon-entre-manos/` y `productos/kits/kit-vela-infidelidad/`; las rutas no se modifican para evitar duplicar archivos.

La ficha “Endulzamiento” utiliza una nueva portada cuadrada sin texto ni precio incrustado, basada en el frasco, los cristales y el símbolo de corazón de la campaña de trabajos de brujería. La lámina informativa se conserva en archivos, pero se retiró de la galería pública; su contenido se trasladó a la descripción textual, la tarjeta utiliza un resumen breve independiente y el precio se presenta como “Desde 40 €” en HTML.

La ficha “Trabajo de Amor Propio” aplica el mismo tratamiento: portada cuadrada sin texto ni precio incrustado basada en el corazón de cristal violeta de la campaña, precio “Desde 40 €” en HTML y descripción textual específica sobre autoestima, sanación emocional, energía e intención. La antigua lámina informativa permanece en archivos, pero ya no forma parte de la galería pública.

La campaña de trabajos de brujería se completa con cinco fichas nuevas: Volteo y Abre Caminos desde 50 €, y Lectura de Tarot, Lectura de Oráculo y Lectura de Runas desde 5 €. Cada ficha utiliza una portada cuadrada limpia derivada de su tarjeta del cartel, sin rótulos ni precios incrustados, y mantiene una descripción genérica hasta recibir información específica del cliente. “Lectura de Oráculo” conduce directamente a seis tiradas: la nueva Tirada de Oráculo, la Tirada de Ocultismo y las de María Aranguren, Santa Muerte, Caseta de Jardín y Año del Jardín. La antigua ficha “Tiradas de Tarot” permanece oculta y conserva sus archivos a la espera de las nuevas imágenes.

“Lectura de Tarot” conduce a dos fichas independientes: “Tirada sencilla de Tarot”, desde 5 €, y “Tirada de Cruz Celta”, desde 12 €, ambas con sus nuevas imágenes WebP. Se corrigió la denominación provisional errónea “cruz delta”. El acceso aplica el filtro Tarot, mientras “Lectura de Oráculo” conserva su filtro independiente, ahora con seis tiradas. Desde el 7 de noviembre de 2026, las tiradas se consideran subproductos de sus trabajos mediante `collectionOnly: true`: no aparecen ni cuentan en el panel principal “Lecturas y trabajos”, que muestra únicamente los siete trabajos, y el filtro visible de Tiradas se retiró. Las ocho tiradas siguen accesibles desde la categoría correspondiente, al entrar en “Lectura de Tarot” o “Lectura de Oráculo” cuando pertenecen a esas colecciones, y mediante búsqueda.

Tarifa de tiradas desde el 2 de noviembre de 2026, según el número de cartas: 3 cartas desde 5 €, 4 cartas desde 8 € y más de 4 cartas desde 12 €. Tirada sencilla de Tarot, Oráculo de María Aranguren y Oráculo de la Santa Muerte, desde 5 €; Oráculo de la Bruja Verde · Año del Jardín, desde 8 €; Tirada de Cruz Celta y Oráculo de la Bruja Verde · Caseta de Jardín, desde 12 €.

El 23 de noviembre de 2026 se incorporaron tres referencias: el Pack de velas · Edición navideña, con dos velas redondas de naranja y canela y de pino por 24,95 €, dentro de Velas y de la colección Navidad; la Tirada de Ocultismo; y una nueva Tirada de Oráculo. La Tirada de Oráculo muestra siete cartas y aplica la tarifa de más de cuatro cartas, desde 12 €. La Tirada de Ocultismo, de ocho cartas, tiene un precio especial de 10 € fijado por el cliente. Las dos se integran en la colección Oráculo, de modo que “Lectura de Oráculo” reúne seis tiradas.

El 30 de noviembre de 2026 se añadió el trabajo “Limpieza energética”, justo después de Abre Caminos. Funciona como “Lectura de Tarot”: su tarjeta no tiene ficha propia y abre la vista `?servicio=trabajos&coleccion=limpieza-energetica`, que muestra tres subtrabajos con `collectionOnly: true` y colección “Limpieza energética”: Limpieza energética personal, Limpieza de huevo y Limpieza energética de casa. El 1 de diciembre de 2026 se incorporaron las imágenes definitivas del cliente, un cuarto subtrabajo, “Asesoramiento de limpieza energética” (sesión de 30 minutos para aprender a hacer limpiezas propias), y los precios: personal desde 60 €, de huevo 30 € (30 minutos), de casa desde 90 € y asesoramiento desde 15 €; la tarjeta principal muestra “Desde 15 €”. Las imágenes llevan sufijo `-01` para no chocar con la caché de las provisionales. Como comparte nombre de colección con el Kit de limpieza energética, esa vista también filtra el catálogo superior a ese kit.

## Funcionalidad terminada

- Navegación principal y navegación adaptable a móvil.
- Categorías, subcategorías y colecciones.
- Buscador de productos.
- Filtros y ordenación del catálogo.
- Carga progresiva de tarjetas.
- Fichas de producto con galería.
- Las fichas con una sola imagen muestran únicamente la fotografía principal y omiten la miniatura redundante.
- Enlaces de contacto por WhatsApp, Instagram y correo.
- Conversión y organización de las imágenes WebP.
- Paquete de iconos del sitio y manifest web enlazados en todas las páginas activas.
- Imágenes de portada, colección San Valentín y taller artesanal de Manu integradas en WebP con variantes adaptables de 768 y 1536 píxeles; la escena activa de Manu es la revisión `v2` de constitución ligeramente más delgada.
- Selector claro/oscuro disponible en todas las páginas mediante una vela artesanal: apagada en modo claro y encendida en modo oscuro. Respeta el sistema y guarda la elección localmente.
- La sección “Detrás de SH Esotéricos” presenta a Manu como emprendedor, artesano, brujo y devoto de la Santa Muerte, junto con su trabajo artesanal y las principales familias de productos.
- La tarjeta final de contacto ofrece únicamente accesos mediante iconos a Instagram y WhatsApp; el correo permanece visible como dato, pero ya no aparece como botón hasta completar su configuración.
- Se retiró el bloque introductorio “Atención personalizada / Servicios” y sus dos tarjetas de acceso redundantes. El catálogo de consultas permanece visible para conservar el acceso directo a las cuatro tiradas de Oráculo y a los trabajos disponibles.
- La sección “Colecciones temporales” se organiza en dos bloques compactos de tarjetas. “Colección de temporada” contiene San Valentín, San Juan, Halloween y Navidad —las cuatro activas y enlazadas— y reservas todavía vacías para Sant Jordi y Pascua. San Juan muestra los dos kits de Noche de San Juan. Halloween reúne cinco productos: cuatro velas —Colección Calabazas, Fantasmas mascota, Fantasmas pequeños y Fantasma con gorro de bruja— y el Adorno de cráneo realista, clasificado en Objetos. Navidad contiene Árboles de Navidad, Gnomos de Navidad, Velón azul de Navidad y, desde el 19 de noviembre de 2026, dos centros de mesa con vela aromática (naranja y canela, y pino; 49,95 €), clasificados en Velas y, desde el 24 de noviembre de 2026 y a petición del cliente, también en Objetos mediante el campo `extraCategories` del catálogo (lista de categorías adicionales; la categoría principal sigue en `category` y define la ficha y las migas de pan). Desde esa fecha la portada abre con un bloque de campaña de Navidad (`.campaign-hero`) a la misma altura que el hero del espectro, con la imagen a la izquierda, el texto a la derecha sobre fondo verde oscuro y enlaces a `coleccion/navidad/` y al centro de mesa de pino. El banner estrecho de Halloween sigue oculto en el HTML para reutilizarlo. “Colección de festividades paganas” presenta Imbolc, Ostara, Beltane, Litha, Lughnasadh, Mabon, Samhain y Yule; Litha está activa y conduce a los mismos kits de Noche de San Juan sin duplicarlos en el catálogo, y Samhain mantiene su colección propia activa. Desde el 19 de noviembre de 2026, Yule también está activa (`coleccion/yule/`) con el Pirograbado de Yule · El renacer de la luz (16 €), que pertenece a la categoría Pirograbados y a la colección Yule.
- Las migas de pan y el enlace de retorno de las fichas conservan el contexto: regresan a la categoría filtrada, a la colección San Valentín o al apartado de servicios correspondiente según el producto.
- La sección “Cómo comprar” cuenta con una secuencia ilustrada propia protagonizada por una misma brujita: vuela y explora el catálogo, consulta un libro, confirma mediante magia y recibe un paquete con el sello SH. Las cuatro escenas adaptables y la referencia reutilizable del personaje se conservan en `assets/images/como-comprar/`.
- El fondo general y los bloques alternos incorporan una trama vectorial repetible de inspiración botánica y esotérica —ramas, luna creciente y destellos— almacenada en `assets/patterns/trama-esoterica.svg`. El mosaico es muy ligero, no requiere una imagen rasterizada y se mantiene discreto tanto en el modo claro como en el oscuro.
- Bajo la navegación principal aparece un banner horizontal y completamente clicable para campañas temporales. La campaña activa es Halloween: reutiliza una imagen ambientada de las velas Calabaza y conduce al catálogo filtrado por “Halloween”. El bloque queda preparado para sustituir texto, imagen y colección según el próximo evento.
- Las seis tarjetas principales de categoría incorporan ilustraciones WebP con transparencia, creadas como una misma familia visual: jabón botánico, vela encendida, kit ritual, tintura, objetos esotéricos y pirograbado. Los recursos se encuentran en `assets/images/categorias/` y se muestran como elementos decorativos que no duplican la información accesible del enlace.

## SEO

El 31 de octubre de 2026 se completó la fase 1 de SEO técnico:

- `robots.txt` y `sitemap.xml` en la raíz.
- `.htaccess` para Hostinger: redirección 301 de `www` al dominio sin `www`, redirecciones 301 de las antiguas `brujeria.html` y `estructura.html`, 404 para `archivo/`, `scripts/`, `productos-originales/` y los archivos `.md` y `.py`, y página `404.html` propia con `noindex`. `.vercelignore` no tiene efecto en Hostinger, que despliega el repositorio completo.
- Portada con título, descripción y `<h1>` orientados a búsquedas («tienda esotérica artesanal», velas, jabones, tinturas), etiqueta `canonical`, Open Graph con la imagen `assets/images/social/sh-esotericos-og.jpg` (1200 × 630) y JSON-LD `OnlineStore` y `WebSite`.
- Fichas: `canonical` y Open Graph fijos en Lobos y Fénix; en las plantillas con `?id=` el JavaScript fija `canonical`, `og:title` y `og:description`, y marca `noindex` cuando el producto no existe. La vista previa al compartir en WhatsApp o Instagram de esas plantillas muestra todavía la imagen general de la tienda, porque esos servicios no ejecutan JavaScript.
- Se retiró la sección de relleno «Destacados y novedades» y su enlace de navegación. Se dejó una sola imagen con `fetchpriority="high"` en la portada.

El 31 de octubre de 2026 se completó la fase 2, acordada con el cliente:

- `scripts/generar-paginas.py` lee `catalogo-productos.js` y genera HTML estático indexable: `producto/<id>/` (108 fichas), `categoria/<slug>/` (8 categorías: jabones, velas, kits, tinturas, objetos, pirograbados, tiradas y trabajos) y `coleccion/<slug>/` (Halloween, Navidad, San Valentín, Noche de San Juan y Samhain), además de `sitemap.xml` (122 URL). **Debe ejecutarse y versionarse cada vez que cambie el catálogo**: `python3 scripts/generar-paginas.py`. Sustituye al anterior `generar-sitemap.py`.
- Cada ficha incluye título, descripción, `canonical`, Open Graph con la foto del producto, galería sin JavaScript obligatorio, enlace de WhatsApp ya escrito, productos relacionados y JSON-LD `BreadcrumbList` más `Product` (solo si tiene precio) o `Service` (tiradas y trabajos). Las categorías y colecciones llevan `CollectionPage` con `ItemList`. Los textos introductorios de categorías y colecciones están en el propio script.
- Se eliminaron `producto-catalogo.html/.js`, `producto-pirograbado.html/.js`, `producto-lobos.html` y `producto-fenix.html`; `.htaccess` redirige con 301 las URL antiguas (`?id=` y las dos colecciones) a las nuevas. Los textos propios de Lobos y Fénix se trasladaron al campo `points` del catálogo.
- `detailUrl` del catálogo apunta ahora a `producto/<id>/`. Las tarjetas de categoría y colección de la portada enlazan a sus páginas reales; con JavaScript siguen filtrando dentro de la portada, y Ctrl+clic abre la página.
- SEO local: Manu está en Barcelona y vende por la web, en persona y por Wallapop. La tienda declara Barcelona en JSON-LD (`address`, `areaServed`) y los textos mencionan la entrega en persona en Barcelona. Falta el enlace del perfil de Wallapop para añadirlo a `sameAs` y al contacto.

Fase 3: descripciones y textos alternativos únicos, textos de categoría, guías, Google Search Console y Google Business Profile.

Fase 3, textos legales (2 de noviembre de 2026): `aviso-legal/`, `privacidad/`, `cookies/` y `condiciones/` se generan con `scripts/generar-paginas.py` (constantes `TITULAR` y `LEGALES`) y se enlazan desde el pie de todas las páginas. Titular: Manuel Martín Domínguez, NIF 46785189S, localidad 08820 El Prat de Llobregat (Barcelona). Por decisión del cliente no se publica todavía la dirección completa, aunque la LSSI pide el domicilio; añadirla en `TITULAR` cuando se decida. Llevan `noindex, follow` y no están en el sitemap porque contienen datos personales. La web no usa cookies; solo `localStorage` para el tema. Los textos son una base razonable, no asesoramiento jurídico: conviene que Manu confirme forma de pago, régimen fiscal y plazos.

Descripciones de plantilla: el 7 de noviembre de 2026 se publicaron textos propios para los 39 productos (bálsamos, kits de jabón y bálsamo, jabones naturales y ritualizados, y esencias). Los redactó el cliente con IA y se revisaron: sin markdown ni emojis, sin frases repetidas entre productos, con el nombre «Esencia» del catálogo y sin promesas de salud. En el catálogo, `description` admite párrafos separados por una línea en blanco (el primero es la entradilla de la ficha), `summary` es el texto corto de tarjetas y meta, y `pointsTitle` pone un título sobre la lista `points`. Quedan pendientes las 5 lecturas y trabajos con texto compartido (Volteo, Abre Caminos y Lectura de Tarot, Oráculo y Runas), que el cliente dejó en blanco.

## Portada con escena del espectro (rama `portada-espectro`, en revisión)

Propuesta del 2 de noviembre de 2026, todavía sin publicar. Versión revisada: la escena ocupa el recuadro visual de la portada (en lugar de la foto de velas), junto al texto, sin menús laterales.

- La campaña de Halloween terminó: su franja se conserva en `index.html` con el atributo `hidden` para reutilizarla.
- En el bloque «Hecho a mano en Barcelona», la foto de velas se sustituye por una escena animada: un espectro encapuchado tras un mostrador (velas, bola de cristal, tarot y un esqueleto en vitrina) que gira y señala hacia el cursor. El texto, el H1 y los botones no cambian.
- Archivos: `escena.css`, `escena.js` y `assets/escena/` (fondo, suelo, mostrador y 63 fotogramas WebP del espectro en `assets/escena/espectro/`, unos 3,5 MB).
- Rendimiento: se muestra primero un fotograma fijo; los fotogramas se cargan tras el evento `load` y la animación se detiene cuando la escena sale de pantalla. Con `prefers-reduced-motion` la escena queda quieta.
- Pendiente: sustituir el fondo provisional por la imagen definitiva.

## Pendiente inmediato

1. Continuar el estilo visual definitivo: colores, tipografías y tratamiento fotográfico.
2. Completar los precios pendientes y el resto de datos comerciales: medidas, materiales, disponibilidad y variantes. Falta identificar la correspondencia exacta de los velones pequeño y grande, las velas ritualizadas de dos unidades, la vela Corazón, las tinturas Intuición y Tercer ojo, y los pirograbados por medida; los inciensos de la tarifa todavía no están cargados en el catálogo.
3. Textos legales publicados; falta añadir la dirección completa del titular cuando el cliente lo autorice.
4. Configurar el correo `info@sh-esotericos.com` y decidir el flujo del formulario de contacto.
5. Realizar pruebas finales en móvil, escritorio y navegadores principales.

## Datos de contacto

- Responsable comercial: Manu.
- Teléfono y WhatsApp: +34 640 31 97 26.
- Instagram: https://www.instagram.com/sh_esotericos/.
- Correo previsto: info@sh-esotericos.com.
- Dominio: https://sh-esotericos.com/.

## Criterio para continuar

Cada nuevo bloque de trabajo debe actualizar este documento cuando cambie una decisión técnica, se incorpore una categoría o se complete una tarea importante.
