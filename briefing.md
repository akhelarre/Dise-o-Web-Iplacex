---
id: acad-web-briefing-html-optica-jyc
objType: note
clados: 02_ACADEMICS
level: private
stability: float
lang: es
momentum: "2026-12-29"
tags:
  - dev-web
  - html
  - briefing
  - cliente
---

# Briefing de Estructura HTML Manual — Óptica JyC

> **Objetivo:** Mapa de contenidos para maquetar la estructura **HTML5** (Etapa 1 — Evaluación N°1 Iplacex: sin estilos CSS ni JavaScript innecesario). Todo texto de negocio proviene estrictamente del briefing entregado por el cliente; lo ausente queda marcado como `[PENDIENTE]` (*Invariant 0*, nunca inventar copy ni testimonios).

---

## 1. Datos Generales del Proyecto

- **Marca:** Óptica JyC
- **Modalidad / Ubicación:** Solo online y a domicilio (Santiago) + operativos a terreno + envíos a todo Chile *(sin tienda física)*.
- **Correo de contacto:** `opticajyc@gmail.com`
- **WhatsApp Business:** `+56927550322` *(formato oficial `https://wa.me/56927550322?text=<UTF-8>`, solo dígitos, con `target="_blank" rel="noopener noreferrer"` y sin datos clínicos/personales en `?text=`)*.
- **Redes sociales:**
  - Instagram: `@optica_jyc` (`https://www.instagram.com/optica_jyc/` — solo enlaces directos + vitrina local; sin `<iframe>`, `embed.js`, API ni *hotlinking*)
  - TikTok: `opticajyc` (`https://www.tiktok.com/@opticajyc` — confirmar enlace con el cliente)
  - Facebook: `Optica JyC` (`[PENDIENTE: confirmar URL exacta de la página]`)
  - Otras: `NO TENGO`

---

## 2. Estructura HTML5 (`index.html`)

```text
<body>
  <header>                  <!-- Logo + <nav> anclas internas -->
  <main>
    <section id="hero">               <!-- 1. Portada / Banner principal -->
    <section id="servicios">          <!-- 2. 4 tarjetas (<article>) de servicios -->
    <section id="por-que-elegirnos">  <!-- 3. 3 pilares de valor -->
    <section id="quienes-somos">      <!-- 4. Historia, Misión y Visión -->
    <section id="guia-cristales">     <!-- 5. Tipos de cristales, filtros y lentes de sol -->
    <section id="como-comprar">       <!-- 6. Paso a paso (Domicilio Stgo vs. Online Regiones) + vitrina catálogo/Instagram -->
    <section id="pagos-garantias">    <!-- 7. Medios de pago y 4 garantías -->
    <section id="empresas-terreno">   <!-- 8. Propuesta operativos + galería + <form> contacto -->
    <section id="testimonios">        <!-- 9. Placeholder [PENDIENTE REDACCIÓN CLIENTE] -->
    <section id="faq">                <!-- 10. Preguntas frecuentes (<details>/<summary>) -->
  </main>
  <footer id="contacto">    <!-- Contacto, <nav> redes sociales, modalidad sin tienda física -->
  <a class="whatsapp-float"> <!-- Botón flotante WhatsApp +56927550322 con ?text= UTF-8 -->
</body>
```

### Restricciones Técnicas (Etapa 1 vs. Etapa 2+)
- **Etapa 1 (Evaluación N°1 — Iplacex):** HTML5 semántico puro, **sin `<link rel="stylesheet">` ni `<script>`** activos, rutas relativas en minúsculas sin tildes ni espacios (`img/archivo.webp`), único `<h1>` (`#hero`), secuencia `h1`–`h4`, `<label for>` externo visible en formularios y `<details>`/`<summary>` nativo en FAQ.
- **Accesibilidad / ARIA:** Nunca colocar `aria-label` en `<div>` sin `role` (usar `role="group"`) ni en `<ul>` (envolver redes sociales en `<nav aria-label="Redes sociales">`).
- **Privacidad en `wa.me`:** Prellenar `?text=` solo con intención comercial (modelo o servicio); nunca incluir dioptrías/receta, RUT, nombre de paciente ni dirección.
- **Etapa 2+ (CSS futuro para UX ~50+ / presbicia):** Contraste WCAG >= 4.5:1 (ideal 7:1), cuerpo >= 16–18px, interlineado `1.5`, zoom 200 % sin solapamientos, objetivos táctiles >= 44x44px y grilla visual tipo Instagram sobre el mismo HTML semántico.

---

## 3. Desglose por Sección (Etiquetas + Copy Exacto)

### `0. <header>` y `<nav>`
- **Logo / Nombre:** `Óptica JyC` (`<a>` o `<span>`, reservar `<h1>` para el Hero).
- **Enlaces de navegación (`<ul>` > `<li>` > `<a href="#...">`):**
  - `#servicios` — Servicios
  - `#quienes-somos` — Quiénes Somos
  - `#guia-cristales` — Guía de Cristales
  - `#como-comprar` — Cómo Comprar
  - `#empresas-terreno` — Operativos a Terreno
  - `#faq` — Preguntas Frecuentes
  - `#contacto` — Contacto

---

### `1. <section id="hero">` — Banner Principal / Portada
- **`<h1>`:** Más de 16 años cuidando tu salud visual, donde tú estés.
- **`<p>` (bajada):** Profesionales de la salud visual a tu servicio. Atención a domicilio en Santiago, operativos con alta tecnología a terreno y envíos seguros a todo Chile.
- **CTA (`<a>`):** Enlace interno a `#como-comprar` y enlace a WhatsApp con texto prellenado UTF-8 (`https://wa.me/56927550322?text=...`, `target="_blank" rel="noopener noreferrer"`).
- **`<img>`:** `[PENDIENTE: imagen principal / portada]`.

---

### `2. <section id="servicios">` — Servicios
- **`<h2>`:** Nuestros Servicios
- **4 `<article>` (uno por servicio, cada uno con enlace descriptivo `wa.me` prellenado según servicio):**
  1. **`<h3>` Venta Online Asistida:** Explora nuestro catálogo digital. Aunque compres online, **no te dejamos solo**: te asesoramos y acompañamos en cada paso del proceso para elegir el cristal y el marco perfecto para ti.
  2. **`<h3>` Atención a Domicilio (Exclusivo Santiago):** Llevamos la óptica a tu hogar. Nos trasladamos dentro de Santiago para ofrecerte una atención cómoda, personalizada y experta sin que tengas que salir.
  3. **`<h3>` Operativos a Terreno con Alta Tecnología:** Trasladamos nuestra consulta a empresas, instituciones y comunidades. Contamos con equipos tecnológicos avanzados para realizar exámenes visuales completos *in situ*.
  4. **`<h3>` Envíos a Regiones:** Si estás fuera de Santiago, ¡no te preocupes! Despachamos tus lentes listos a cualquier rincón del país con total eficacia, rapidez y seguridad.

---

### `3. <section id="por-que-elegirnos">` — Por Qué Elegirnos
- **`<h2>`:** Por qué elegirnos
- **Lista (`<ul>` o 3 `<article>`):**
  - **Confianza Médica:** Más de 16 años de experiencia nos avalan como profesionales de la salud visual.
  - **Tecnología y Precisión:** Equipamiento tecnológico de punta para exámenes precisos y confección de lentes a tu medida.
  - **Asesoría Humana:** No eres un número de pedido. Te guiamos de forma personalizada, incluso en tus compras virtuales.

---

### `4. <section id="quienes-somos">` — Quiénes Somos, Misión y Visión
- **`<h2>`:** Quiénes Somos
- **`<p>`:**
  - En Óptica JyC somos un equipo de profesionales de la salud visual con más de 16 años de experiencia en el rubro. Nacimos con el propósito de acercar la salud visual a las personas, rompiendo con los esquemas de la óptica tradicional.
  - Nos diferenciamos por nuestra movilidad y respaldo técnico: contamos con equipos de alta tecnología para realizar exámenes visuales completos en terreno (empresas e instituciones) y disponemos de la maquinaria necesaria para la confección de lentes personalizadas según las necesidades exactas de cada paciente. Combinamos trayectoria médica, innovación y calidez humana para entregarte la mejor solución óptica, estés donde estés.
- **`<article>` Misión (`<h3>`):** Nuestra misión es brindar soluciones de salud visual integrales y personalizadas, combinando más de 16 años de experiencia profesional con tecnología de vanguardia. Nos dedicamos a confeccionar lentes de alta precisión y a acercar la atención óptica a nuestros clientes a través de un servicio flexible que incluye exámenes a terreno, atención a domicilio en Santiago y una venta online con asesoría continua, garantizando confianza, seguridad y comodidad en cada rincón de Chile.
- **`<article>` Visión (`<h3>`):** Ser la óptica líder en servicios ópticos móviles y digitales en el país, reconocida por fusionar la precisión clínica con la comodidad del hogar. Aspiramos a consolidarnos como el referente en atención visual a terreno y a domicilio en Santiago y envíos a todo Chile, garantizando tecnología de vanguardia y lentes 100% personalizados que mejoren la calidad de vida de nuestros pacientes.

---

### `5. <section id="guia-cristales">` — Guía de Cristales y Filtros
- **`<h2>`:** Guía de Cristales y Filtros: ¡Elige el ideal para ti!

#### Bloque 5.1 (`<article>` o sub-`<section>`): `<h3>` 1. Tipos de Cristales (Según tu receta)
- **`<h4>` Monofocales (Una sola distancia):**
  - *¿Qué son?:* Tienen una única fuerza de aumento en todo el cristal.
  - *¿Para quién son?:* Ideales si solo necesitas lentes para una cosa en específico: ver de lejos (como manejar o ver televisión) o ver de cerca (como leer un libro o coser).
- **`<h4>` Bifocales (Dos distancias con línea divisoria):**
  - *¿Qué son?:* Cristales divididos en dos partes visibles. La parte superior sirve para ver de lejos y la pequeña "luneta" de abajo sirve para leer de cerca.
  - *¿Para quién son?:* Para quienes necesitan corregir ambas distancias en un mismo lente y están acostumbrados al diseño tradicional.
- **`<h4>` Progresivos / Multifocales (Todas las distancias en un solo lente, sin líneas):**
  - *¿Qué son?:* La tecnología más moderna. Cambian de aumento de forma gradual y fluida: la parte superior es para lejos, el centro para distancias intermedias (como la pantalla del computador) y la parte inferior para cerca (el celular). ¡Y todo sin ninguna línea marcada en el cristal!
  - *¿Para quién son?:* Perfectos para mayores de 40 años que buscan comodidad total, estética impecable y no quieren estar cambiando de lentes a cada rato.

#### Bloque 5.2: `<h3>` 2. Tratamientos y Filtros de Protección
- **`<h4>` Antirreflejo (Adiós a los brillos molestos):** Elimina los reflejos de luz en tus cristales. Hace que tus ojos se vean claramente (sin el efecto espejo en las fotos) y reduce la fatiga visual al manejar de noche, evitando el encandilamiento de los focos de otros autos.
- **`<h4>` Filtro Azul / Blue Light (Escudo para pantallas):** Bloquea la luz dañina que emiten los celulares, computadores, televisores y luces LED. Evita el cansancio ocular, el enrojecimiento y los dolores de cabeza causados por estar muchas horas trabajando frente a pantallas.
- **`<h4>` Fotocromático (Dos lentes en uno: transparente y de sol):** Cristales inteligentes que reaccionan a la luz del sol. En interiores o de noche son completamente transparentes, pero al salir al aire libre se oscurecen automáticamente para protegerte de los rayos UV. ¡Comodidad total en cualquier ambiente!

#### Bloque 5.3: `<h3>` 3. Lentes de Sol: Colores y Filtros Especiales
- **`<h4>` Lentes Teñidos (Protección con Estilo):** Protegen tus ojos del sol mediante un tinte de color fijo de alta calidad. Cada color tiene un beneficio diferente (`<ul>`):
  - **Tinte Café:** Mejora el contraste y la profundidad de los objetos. Es el color más cómodo para el día a día, ideal para realizar actividades al aire libre y perfecto para personas con ojos sensibles.
  - **Tinte Gris:** El más equilibrado. Reduce la intensidad de la luz general sin alterar los colores de la naturaleza. Todo se ve con su color real, ideal para manejar en días muy soleados.
  - **Tinte Verde:** Reduce el cansancio visual en días de luminosidad variable (nublado/soleado). Ofrece una visión muy nítida y un estilo clásico inigualable.
- **`<h4>` Lentes Polarizados (Máxima Visión sin Reflejos):**
  - *¿Qué son?:* Van un paso más allá del lente de sol común. Tienen un filtro especial que bloquea el resplandor que rebota en superficies planas como el pavimento mojado, el agua, la nieve o el capó de los autos.
  - *¿Por qué elegirlos?:* Eliminan el 100% del brillo molesto. Son obligatorios para conductores frecuentes, pescadores, deportistas o cualquier persona que busque una visión ultra nítida, segura y descansada bajo el sol.
- **`<figure>` / `<img>` (imagen del briefing original):** `[PENDIENTE: extraer y guardar la imagen incrustada [image1] del documento del cliente (guía de cristales / lentes de sol) con atributo alt descriptivo]`.

---

### `6. <section id="como-comprar">` — Proceso de Compra y Atención (Paso a Paso)
- **`<h2>`:** Proceso de Compra y Atención
- **Dos `<article>` con listas ordenadas (`<ol>`):**
  - **`<h3>` Para Atención a Domicilio (Santiago):**
    1. Agendas tu hora por la web o WhatsApp.
    2. Vamos a tu casa con el muestrario de marco más de 180 variedad de armazones.
    3. Confeccionamos tu lente a medida.
    4. Te lo entregamos en tu domicilio.
  - **`<h3>` Para Venta Online (Regiones):**
    1. Elige tu marco en el catálogo.
    2. Nos envías tu receta (te asesoramos por WhatsApp para elegir el cristal correcto).
    3. Fabricamos tu lente personalizado.
    4. Despachamos a tu región con total seguridad.
- **Bloque 6.1 — Vitrina Visual de Catálogo inspirada en Instagram (`#catalogo-instagram`, `[PENDIENTE]` de fotos y modelos reales):**
  - Estructura HTML5 local (sin `<iframe>`, sin `embed.js`, sin API ni *hotlinking* `cdninstagram.com`): tarjetas `<figure>` con `<img>` local en `img/` + `<figcaption>` + enlace directo `https://wa.me/56927550322?text=...` prellenado con el modelo seleccionado (solo intención comercial, sin datos clínicos).
  - Enlace directo al perfil oficial: `https://www.instagram.com/optica_jyc/` (`target="_blank" rel="noopener noreferrer"`).

---

### `7. <section id="pagos-garantias">` — Medios de Pago y Garantías
- **`<h2>`:** Medios de Pago y Garantías
- **`<article>` Medios de Pago y Financiamiento (`<h3>`):** Aceptamos todo tipo de tarjetas de débito y crédito, presencial o link de pago (Mercado Pago) 3 y 6 cuotas sin interés, transferencias electrónicas y efectivo para las atenciones presenciales.
- **`<article>` Garantías y Respaldo (`<h3>` + `<ul>`):**
  - **Garantía de receta:** Garantía de adaptación de los cristales según la receta médica.
  - **Garantía de Progresivos:** Si no te adaptas a tu lente progresivo en los primeros 30 días, cambiamos tus lentes por uno de lejos y otro de cerca, sin costo para ti.
  - **Garantía Cristales:** 1 año de garantía para todos los cristales de Laboratorio (desprendimiento de capas, craquelado o fallas de material).
  - **Garantía del marco:** Cobertura por fallas de fábrica.

---

### `8. <section id="empresas-terreno">` — Empresas, Juntas de Vecinos y Comunidades
- **`<h2>`:** Operativos de Oftalmología en Terreno
- **`<p>`:** `[PENDIENTE: incorporar texto del documento adjunto "Propuesta de Jornadas de oftalmología en terreno"]`.
- **`<div role="group" aria-label="Galería de operativos">` / `<figure>`:** `[PENDIENTE: incorporar imágenes reales adjuntas de jornadas de oftalmología en img/ con atributo alt descriptivo]`.
- **`<form>` de contacto institucional (con `<fieldset>`/`<legend>` y `<label for="...">` visible fuera de cada campo):**
  - `<label>` + `<input type="text" required>` — Nombre de contacto
  - `<label>` + `<input type="text" required>` — Empresa / Junta de vecinos / Comunidad
  - `<label>` + `<input type="email" required>` — Correo electrónico
  - `<label>` + `<input type="tel" required>` — Teléfono / WhatsApp
  - `<label>` + `<textarea>` — Mensaje / cantidad estimada de personas
  - `<button type="submit">` — Solicitar operativo a terreno
- **Canal directo alternativo (`<a>`):** Enlace `wa.me` prellenado para cotizar operativo en terreno (`%0A` para separar institución).

---

### `9. <section id="testimonios">` — Testimonios
- **`<h2>`:** Testimonios
- **Estado:** `[PENDIENTE — Cliente indica: "Puedo tener… pero no sé cómo necesita que lo redacte"]`.
- **Estructura sugerida para maquetar el contenedor ahora:** 3 `<figure>` con `<blockquote><p>...</p></blockquote>` + `<figcaption>` marcados como `[PENDIENTE]` hasta recibir los reales (nunca inventar testimonios).

---

### `10. <section id="faq">` — Preguntas Frecuentes
- **`<h2>`:** Preguntas Frecuentes
- **Usar `<details>` + `<summary>` (nativo HTML5, cero JS requerido):**
  1. **¿Hacen el examen visual a domicilio?** Sí, hacemos examen con un pequeño valor adicional.
  2. **¿Qué necesito para comprar online?** Tu receta óptica emitida por un oftalmólogo o tecnólogo médico con menos de un año de antigüedad.
  3. **¿Cuánto tarda la entrega?** Entre 3 a 5 días hábiles desde la confirmación de la receta; a regiones 1 día hábil más.

---

### `11. <footer id="contacto">` + Botón Flotante WhatsApp
- **Modalidad:** Atención solo online y a domicilio (Santiago) · Envíos a todo Chile *(sin tienda física)*.
- **Correo:** `<a href="mailto:opticajyc@gmail.com">opticajyc@gmail.com</a>`
- **WhatsApp:** `<a href="https://wa.me/56927550322?text=..." target="_blank" rel="noopener noreferrer">+56 9 2755 0322</a>`
- **Redes (`<nav aria-label="Redes sociales">` > `<ul>`):**
  - Instagram: `<a href="https://www.instagram.com/optica_jyc/" target="_blank" rel="noopener noreferrer">@optica_jyc</a>`
  - TikTok: `<a href="https://www.tiktok.com/@opticajyc" target="_blank" rel="noopener noreferrer">opticajyc</a>` *(confirmar URL con el cliente)*
  - Facebook: `Optica JyC` (`[PENDIENTE: confirmar URL exacta de página]`)
- **Botón flotante global (fuera de `<main>`):** `<a href="https://wa.me/56927550322?text=..." target="_blank" rel="noopener noreferrer" aria-label="Contactar a Óptica JyC por WhatsApp">WhatsApp</a>`

---

## 4. Checklist de Pendientes para Pedir al Cliente
- [ ] Imagen principal / portada para `#hero`.
- [ ] Extraer y guardar como archivo optimizado (PNG/WebP en `img/`) la imagen incrustada `[image1]` incluida en la Guía de Cristales y Filtros del documento original.
- [ ] Imágenes reales de las jornadas de oftalmología (mencionadas como adjuntas).
- [ ] Documento de propuesta de Jornadas de oftalmología en terreno (mencionado como adjunto).
- [ ] Testimonios reales (nombre o iniciales + servicio usado + frase breve).
- [ ] Catálogo de marcos (fotos locales + nombres/colores para la vitrina inspirada en Instagram y enlaces `wa.me` por modelo) o URL externa si el catálogo vivirá aparte.
- [ ] URL exacta de la página de Facebook (`Optica JyC`) y confirmación del enlace de TikTok (`@opticajyc`).
- [ ] Confirmación sobre emisión de boleta/factura para eventual reembolso en Isapre/Fonasa/seguros complementarios (si se desea mencionar en `#pagos-garantias` o `#faq`).
- [ ] Logo oficial en SVG/PNG y paleta de colores (para cuando pases a Etapa 2 — CSS).
