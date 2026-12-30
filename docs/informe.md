# Informe de Desarrollo — Evaluación N°1

---

## Portada

- **Institución:** Instituto Profesional Iplacex
- **Asignatura:** Diseño Web
- **Unidad:** Unidad I — Fundamentos de Desarrollo Web
- **Evaluación:** Evaluación N°1 (Trabajo Grupal)
- **Proyecto:** Estructura HTML5 Inicial para **Óptica JyC**
- **Integrantes del grupo:**
  - `[PENDIENTE: Nombre y Apellido — Integrante 1]`
  - `[PENDIENTE: Nombre y Apellido — Integrante 2]`
  - `[PENDIENTE: Nombre y Apellido — Integrante 3]`
  - `[PENDIENTE: Nombre y Apellido — Integrante 4 (ajustar según cantidad real del grupo)]`
- **Docente:** `[PENDIENTE: Nombre del/la docente]`
- **Sección:** `[PENDIENTE: Código de sección]`
- **Fecha de entrega:** `[PENDIENTE: DD/MM/AAAA]`

---

## 1. Introducción

El presente informe documenta el análisis de requerimientos, la implementación estructural y las decisiones técnicas adoptadas para la **Evaluación N°1** de la asignatura **Diseño Web (Unidad I: Fundamentos de Desarrollo Web)**. El trabajo se desarrolla de manera grupal y progresiva sobre un emprendimiento real del rubro óptico chileno: **Óptica JyC**.

**Óptica JyC** cuenta con más de **16 años de experiencia profesional** en salud visual y opera bajo un modelo completamente móvil y digital, **sin tienda física**: ofrece **atención a domicilio en Santiago** (con muestrario de más de 180 armazones), **operativos oftalmológicos a terreno** con equipamiento de alta tecnología para empresas, juntas de vecinos y comunidades, y **venta online asistida por WhatsApp** con envíos a todas las regiones de Chile.

En esta primera etapa, el objetivo consiste en construir una **estructura inicial de página web utilizando exclusivamente HTML5 semántico puro, sin estilos CSS ni JavaScript innecesario**, acompañada de una organización ordenada de archivos y carpetas. Este enfoque permite validar primero la arquitectura de información, la accesibilidad y la fidelidad al cliente —con especial atención a usuarias adultas (~50 años con presbicia) que necesitan lectura clara, navegación predecible y contacto humano directo— antes de incorporar la capa visual CSS en etapas posteriores de la asignatura.

---

## 2. Requerimientos Recibidos

Los antecedentes entregados para el emprendimiento fueron sistematizados en [briefing.md](../briefing.md), que actúa como fuente única de verdad del contenido de negocio. A continuación se resumen los datos, secciones y pendientes identificados:

### 2.1 Datos generales y canales del emprendimiento
- **Marca oficial:** Óptica JyC.
- **Modalidad / ubicación:** Solo online y a domicilio (Santiago), operativos a terreno y envíos a todo Chile *(sin tienda física)*.
- **Correo electrónico:** `opticajyc@gmail.com`.
- **WhatsApp Business:** `+56927550322` (canal principal de asesoría y botón flotante en todo el sitio).
- **Redes sociales:** Instagram (`@optica_jyc`), TikTok (`opticajyc`) y Facebook (`Optica JyC`).

### 2.2 Requerimientos funcionales y de contenido (12 áreas en `index.html`)

| # | Área / Sección (`id`) | Requerimiento del cliente cubierto |
|---|---|---|
| 1 | `<header>` y `<nav>` | Identidad de marca (reservando `<h1>` para portada), navegación plana con 7 anclas internas y botón de asesoría por WhatsApp. |
| 2 | `#hero` | Portada con promesa central (*"Más de 16 años cuidando tu salud visual, donde tú estés."*) y bajada con las tres modalidades de atención. |
| 3 | `#servicios` | 4 servicios diferenciados: Venta Online Asistida, Atención a Domicilio (Santiago), Operativos a Terreno con Alta Tecnología y Envíos a Regiones. |
| 4 | `#por-que-elegirnos` | 3 pilares de valor: Confianza Médica, Tecnología y Precisión, y Asesoría Humana. |
| 5 | `#quienes-somos` | Reseña institucional (2 párrafos), Misión y Visión. |
| 6 | `#guia-cristales` | Guía pedagógica en 3 bloques: Tipos de Cristales (monofocales, bifocales, progresivos), Tratamientos/Filtros (antirreflejo, filtro azul, fotocromático) y Lentes de Sol (teñidos café/gris/verde y polarizados). |
| 7 | `#como-comprar` | Proceso paso a paso en 4 etapas para Domicilio (Santiago, +180 armazones) y 4 etapas para Venta Online (Regiones), junto con vitrina de catálogo inspirada en Instagram (`#catalogo-instagram`). |
| 8 | `#pagos-garantias` | Medios de pago (débito/crédito, Mercado Pago 3 y 6 cuotas sin interés, transferencias, efectivo presencial) y 4 garantías explícitas (receta, 30 días en progresivos, 1 año en cristales de laboratorio y fallas de fábrica en marcos). |
| 9 | `#empresas-terreno` | Espacio para propuesta e imágenes de operativos, más formulario institucional de solicitud y contacto directo por WhatsApp. |
| 10 | `#testimonios` | Sección preparada para reseñas verificadas del cliente. |
| 11 | `#faq` | 3 preguntas frecuentes sobre examen a domicilio, vigencia de receta (`< 1 año`) y plazos de entrega (3 a 5 días hábiles; +1 día en regiones). |
| 12 | `<footer id="contacto">` + Botón WhatsApp | Aclaración de modalidad sin tienda física, correo `mailto:`, WhatsApp, redes sociales y botón flotante global. |

### 2.3 Control de alcances pendientes (`[PENDIENTE]`)
Para preservar la fidelidad estricta al emprendimiento real y **no inventar contenido comercial, testimonios ni especificaciones clínicas**, se dejaron explícitamente registrados y marcados como `[PENDIENTE]` los insumos que el cliente aún debe entregar:
1. Imagen principal de portada (`#hero`).
2. Extracción optimizada de la imagen de referencia de cristales/lentes de sol (`[image1]`) hacia `img/`.
3. Texto definitivo del documento *"Propuesta de Jornadas de oftalmología en terreno"* y fotografías reales de los operativos (`#empresas-terreno`).
4. Testimonios reales de pacientes (`#testimonios`).
5. Fotografías locales y nombres reales de armazones para poblar la vitrina de catálogo (`#catalogo-instagram`).
6. Confirmación de la URL exacta de la página de Facebook (`Optica JyC`) y verificación del perfil de TikTok (`@opticajyc`).
7. Logo oficial en SVG/PNG y paleta de colores corporativos (planificados para la Etapa 2 — CSS).

---

## 3. Desarrollo Técnico (Aplicación de Unidad I)

La implementación en [index.html](../index.html) aplica directamente los cinco contenidos teóricos de la **Unidad I — Fundamentos de Desarrollo Web**:

### 3.1 Protocolo HTTP/HTTPS y modelo cliente-servidor
El sitio fue concebido como un documento web estático liviano. Cuando una usuaria desde su teléfono o computador (cliente) solicita la página mediante el protocolo **HTTP/HTTPS**, el servidor entrega `index.html` y los recursos locales alojados en `img/`.

Dos decisiones técnicas optimizan esta comunicación cliente-servidor:
- **Recursos locales sin dependencias de terceros:** Al evitar scripts externos e incrustaciones de redes sociales, se reduce el número de peticiones HTTP hacia servidores ajenos, mejorando el tiempo de respuesta y evitando fallos por enlaces expirados.
- **Conversión delegada vía URL HTTPS (`wa.me`):** El esquema oficial `https://wa.me/56927550322?text=...` utiliza parámetros *query string* estándar sobre HTTPS para abrir el chat con mensaje prellenado sin requerir un servidor backend propio en esta etapa.

### 3.2 Estructura básica del documento HTML5 (Criterio: Estructura HTML — 15 pts)
`index.html` implementa una estructura HTML5 conforme al estándar W3C:
- Declaración `<!DOCTYPE html>` y atributo de idioma `<html lang="es">` (clave para lectores de pantalla y corrección ortográfica en español).
- Cabecera `<head>` limpia con `<meta charset="UTF-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, `<title>` conciso de `61` caracteres (`<= 70`), `<meta name="description">` basado en el briefing y **sin enlaces a hojas de estilo CSS ni archivos JavaScript**, en estricto cumplimiento de la Etapa 1.
- Regiones semánticas claras (*landmarks*): `<header>`, `<nav>`, un único `<main>` que envuelve las 10 `<section>` numeradas, `<footer id="contacto">` y el enlace global de WhatsApp fuera de `<main>`.
- **Un único `<h1>`** reservado exclusivamente para el mensaje principal del `#hero`, con jerarquía secuencial sin saltos (`1` `<h1>`, `9` `<h2>`, `17` `<h3>`, `8` `<h4>`).

### 3.3 Etiquetas, atributos semánticos y accesibilidad (Criterio: Uso de HTML — 20 pts)
Se priorizó HTML5 nativo para dar significado real a cada tipo de contenido sin recurrir a estilos ni scripts:
- `<article>` para cada unidad autocontenida (servicios, pilares, Misión, Visión, bloques de cristales, modalidades de compra, vitrina de catálogo, medios de pago y garantías).
- `<ol>` para secuencias con orden estricto (los 4 pasos de compra a domicilio y los 4 pasos de venta online) y `<ul>` para listados sin orden jerárquico (menú, tintes de lentes de sol, garantías y redes sociales).
- `<strong>` y `<em>` para énfasis semántico fiel al briefing (*"**no te dejamos solo**"*, *"*in situ*"*, etiquetas de garantías).
- `<details>` y `<summary>` en `#faq` (3 preguntas frecuentes interactivas con comportamiento nativo HTML5 y cero JavaScript).
- `<figure>`, `<blockquote><p>` y `<figcaption>` en `#testimonios` y bloques visuales.
- Atributos ARIA conformes al estándar: `aria-labelledby` en cada `<section>`, `role="group"` con `aria-label` en las galerías/vitrinas (evitando `aria-label` sobre `<div>` genéricos) y `<nav aria-label="Redes sociales">` envolviendo la lista de redes del pie de página.

### 3.4 Imágenes, enlaces y redes sociales (Criterio: Recursos — 15 pts)
- **Imágenes locales:** Se definió la carpeta `img/` y la convención de rutas relativas con atributo `alt` descriptivo dentro de `<figure>` y `<figcaption>`. Al recibirse las imágenes reales del cliente (como `[image1]` de la Guía de Cristales, portada, fotos de jornadas y armazones), los marcadores `<figcaption>[PENDIENTE: ...]</figcaption>` se reemplazarán directamente por `<img src="img/..." alt="...">` con sus pies descriptivos reales, evitando mostrar imágenes rotas mientras el material gráfico está en tránsito.
- **Navegación interna y correo:** 7 anclas internas (`#servicios`, `#quienes-somos`, `#guia-cristales`, `#como-comprar`, `#empresas-terreno`, `#faq`, `#contacto`) verificadas contra sus `id` correspondientes (`0` enlaces rotos) y enlace de correo `mailto:opticajyc@gmail.com`.
- **Enlaces WhatsApp Click to Chat:** 12 enlaces distribuidos estratégicamente (header, hero, cada servicio, modalidades de compra, catálogo, operativos, footer y botón flotante) siguiendo el formato oficial `https://wa.me/56927550322?text=<UTF-8>`, con caracteres españoles y saltos de línea (`%0A`) codificados en porcentaje y atributos de seguridad `target="_blank" rel="noopener noreferrer"`.
- **Redes sociales:** Enlace directo verificado a Instagram (`https://www.instagram.com/optica_jyc/`), enlace a TikTok (`https://www.tiktok.com/@opticajyc`, sujeto a confirmación final del cliente) y referencia explícita a Facebook (`Optica JyC`, marcado `[PENDIENTE: URL directa de la página]` para no inventar una dirección no confirmada).

### 3.5 Formulario HTML (`#empresas-terreno`)
Para instituciones, empresas y juntas de vecinos se implementó un formulario semántico accesible:
- Uso de `<fieldset>` y `<legend>` para agrupar y titular los campos.
- 5 campos con `<label for="...">` visible fuera de cada entrada (`Nombre de contacto`, `Empresa / Junta de vecinos / Comunidad`, `Correo electrónico`, `Teléfono / WhatsApp` y `Mensaje / Cantidad estimada de personas`), sin depender de `placeholder` como etiqueta.
- Tipos HTML5 adecuados (`type="text"`, `type="email"`, `type="tel"`, `<textarea>`), validación nativa con `required` y `<button type="submit">`.
- Atributos `autocomplete` (`name`, `organization`, `email`, `tel`) en los 4 `<input>` para cumplir con el criterio de accesibilidad **WCAG 1.3.5** (*Identify Input Purpose*) y reducir errores de escritura en usuarias ~50+ sin requerir CSS ni JS.
- **Justificación de `action="#"`:** En esta Evaluación N°1 (sitio estático HTML5 sin servidor backend de procesamiento), el atributo `action="#"` junto con `method="post"` permite demostrar la estructura, los controles y la validación nativa del formulario en navegador sin generar errores HTTP 404 al probar el envío; en una etapa con backend o servicio de formularios se reemplazará por el *endpoint* definitivo. Como respaldo operativo inmediato, debajo del formulario se ofrece un enlace directo `wa.me` prellenado para cotizar operativos por WhatsApp.

### 3.6 Organización de archivos y carpetas (Criterio: Organización — 10 pts)
El proyecto mantiene una estructura ordenada, portable y compatible con servidores web sensibles a mayúsculas/minúsculas:

```text
Dise-o-Web-Iplacex/
├── index.html      # Documento HTML5 principal (Etapa 1: sin CSS ni JS)
├── briefing.md     # Requerimientos sistematizados del cliente
├── img/            # Carpeta preparada para imágenes locales optimizadas (rutas relativas)
└── docs/
    └── informe.md  # Informe de desarrollo de Evaluación N°1
```

Todos los archivos, carpetas e identificadores (`id`) usan **minúsculas**, guiones medios (`-`), sin tildes ni espacios, y referencias relativas (nunca rutas absolutas locales).

### 3.7 Verificación técnica aplicada
El documento [index.html](../index.html) fue sometido a validación automatizada con `html-validate` bajo los conjuntos `standard`, `recommended`, `a11y` y `document`, obteniendo **0 errores y 0 advertencias**, confirmando además:
- `1` único `<h1>` y `0` saltos de jerarquía de encabezados.
- `27` identificadores únicos (`0` duplicados, `0` tildes) y `0` anclas internas rotas.
- `15/15` enlaces externos con `rel="noopener noreferrer"` y `12/12` enlaces `wa.me` decodificados correctamente en UTF-8 sin datos clínicos.

---

## 4. Decisiones Adoptadas y Justificación

| Decisión de implementación | Justificación técnica, académica y de negocio |
|---|---|
| **HTML5 semántico puro sin CSS ni JS en Etapa 1** | Cumple estrictamente el objetivo de la Evaluación N°1 de Iplacex y obliga a validar que el documento sea legible, lógico y navegable solo con semántica nativa antes de aplicar estilos en Etapa 2. |
| **Diseño centrado en UX para mujeres ~50+ (presbicia)** | Siguiendo recomendaciones de Nielsen Norman Group y W3C WAI / WCAG 2.2, se adoptó navegación plana de 7 anclas, tono adulto y respetuoso (sin paternalismo), `<label for>` externo con `autocomplete` (WCAG 1.3.5), `<details>`/`<summary>` sin JS y enlaces descriptivos. Para Etapa 2 (CSS) quedan definidos contraste `>= 4.5:1` (ideal `7:1`), cuerpo `>= 16–18px`, interlineado `1.5`, zoom `200 %` y áreas táctiles `>= 44x44px`. |
| **Énfasis en señales de confianza para óptica sin local físico** | El análisis del mercado óptico chileno mostró que la mayor barrera online es no poder probar los marcos ni confiar en la precisión del cristal. Por ello se destacan los 16+ años de experiencia, el muestrario de +180 armazones a domicilio en Santiago, la asesoría humana por WhatsApp para regiones, Mercado Pago (3 y 6 cuotas sin interés), la garantía de 30 días en progresivos y 1 año en cristales. |
| **WhatsApp Click to Chat con UTF-8 y frontera de privacidad** | Usar `https://wa.me/56927550322?text=...` resuelve la conversión con un clic en HTML puro sin JavaScript. Por privacidad, el texto prellenado transporta **solo la intención comercial** (servicio o armazón) y nunca datos sensibles (receta/dioptrías, RUT, nombre o dirección), evitando exponer datos clínicos en historiales de navegador o registros HTTP; la receta se comparte directamente dentro del chat cifrado. |
| **Integración con Instagram sin `<iframe>`, `embed.js` ni API** | Se conecta `@optica_jyc` mediante enlaces directos y una vitrina local `#catalogo-instagram` (`<figure>` + `<img>` local + CTA `wa.me`). Se descartaron embeds y APIs de Meta porque introducen JavaScript pesado de terceros, cookies, dependencias externas y texto pequeño de bajo contraste poco cómodo para presbicia, además de evitar el *hotlinking* a URLs temporales de `cdninstagram.com`. |
| **Transparencia ante datos `[PENDIENTE]`** | En lugar de fabricar testimonios, fotos falsas o URLs no verificadas (como el enlace de Facebook), se preservaron marcadores explícitos que reflejan el estado real del encargo con el cliente y facilitan su actualización inmediata al recibir los insumos definitivos. |

---

## 5. Aporte Individual del Grupo (10 pts)

> **Instrucción previa a la entrega en Blackboard:** Completar los nombres reales de cada integrante y ajustar las tareas ejecutadas según la distribución efectiva del equipo.

| Integrante | Rol / Área de responsabilidad | Contribuciones concretas en Evaluación N°1 | Evidencia en entregables |
|---|---|---|---|
| `[PENDIENTE: Nombre Integrante 1]` | Levantamiento de requerimientos, investigación UX y mercado chileno | Análisis del briefing entregado por Óptica JyC, investigación de mercado óptico chileno y principios UX ~50+, definición de alcance y matriz de pendientes. | `briefing.md`, secciones 2 y 4 de `docs/informe.md` |
| `[PENDIENTE: Nombre Integrante 2]` | Arquitectura y maquetación semántica HTML5 | Construcción de la estructura HTML5 pura sin CSS (`<header>`, `<nav>`, `<main>` con 10 secciones `#hero`–`#faq`, `<footer>`) y jerarquía `h1`–`h4`. | `index.html` (estructura y contenido semántico) |
| `[PENDIENTE: Nombre Integrante 3]` | Recursos, integraciones WhatsApp/Instagram y formulario | Codificación UTF-8 de los 12 enlaces `wa.me`, vitrina local `#catalogo-instagram`, enlaces directos de redes, formulario `#empresas-terreno` con `autocomplete` y organización de carpetas `img/` y `docs/`. | `index.html` (enlaces, `<form>`, redes), estructura de carpetas |
| `[PENDIENTE: Nombre Integrante 4]` | Validación técnica, accesibilidad e informe final | Auditoría de sintaxis HTML5 y ARIA (`html-validate`), verificación de anclas y enlaces externos, consolidación y revisión final del informe grupal. | Validación `0` errores de `index.html`, `docs/informe.md` |

---

## 6. Conclusión

El desarrollo de la estructura HTML5 inicial de **Óptica JyC** permitió aplicar de manera concreta los fundamentos de la **Unidad I** —desde el modelo cliente-servidor sobre HTTP hasta la semántica de documentos, formularios accesibles, enlaces seguros y organización de recursos— sobre un caso de negocio real en Chile.

Prescindir de estilos CSS y JavaScript en esta primera entrega demostró que una arquitectura semántica limpia ya resuelve lo esencial del problema: claridad informativa para usuarias adultas (~50 años), transparencia frente a una operación sin tienda física y conversión directa por WhatsApp sin fricción técnica. Con `index.html` validado sin errores y la estructura de carpetas (`img/`, `docs/`) preparada, el proyecto queda en condiciones óptimas para recibir el material fotográfico definitivo del cliente e incorporar la capa de estilos CSS responsivos en la siguiente etapa de la asignatura sin necesidad de reescribir la base HTML.

---

## Referencias Consultadas

- **WhatsApp Help Center — Click to Chat:** `https://faq.whatsapp.com/5913398998672934`
- **MDN Web Docs — HTML `<a>`, `rel="noopener"`, `<details>`, `<figcaption>`:** `https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a`
- **W3C WAI — Developing Websites for Older People & WCAG 2.2 Contrast:** `https://www.w3.org/WAI/older-users/` · `https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html`
- **Nielsen Norman Group — Usability for Senior Citizens:** `https://www.nngroup.com/articles/usability-for-senior-citizens/`
- **Referencias del mercado óptico chileno y tendencias 2026 (~50+):** `bonoboss.cl`, `buhu.cl`, `ryk.cl`, `visio-net.es`, `oftalmos.cl`, `espaciovision.cl`.
