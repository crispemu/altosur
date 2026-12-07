---
name: Ingeniería Alto Sur SPA
description: Mantenimiento industrial integral de plantas mineras — sitio estático
colors:
  carbon: "#14171a"
  plancha: "#101315"
  acero: "#1e2226"
  acero-borde: "#3a4046"
  hormigon: "#f2f0eb"
  hormigon-sombra: "#e9e6df"
  amarillo-seguridad: "#f5b71d"
  dorado-oscuro: "#8a5c08"
  gris-tecnico: "#6b7075"
  gris-sobre-negro: "#9aa1a6"
typography:
  display:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(3rem, 7.4vw, 6rem)"
    fontWeight: 700
    lineHeight: 0.86
    letterSpacing: "0.005em"
  headline:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(2rem, 4.4vw, 3.4rem)"
    fontWeight: 700
    lineHeight: 0.94
  title:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(1.4rem, 2.6vw, 2rem)"
    fontWeight: 600
    lineHeight: 1.02
  body:
    fontFamily: "Montserrat, Segoe UI, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: "IBM Plex Mono, Consolas, monospace"
    fontSize: "0.7rem"
    fontWeight: 400
    letterSpacing: "0.13em"
rounded:
  none: "0"
  system: "2px"
spacing:
  gutter: "clamp(1.25rem, 4vw, 3rem)"
  container: "1200px"
  section: "clamp(4rem, 9vw, 7.5rem)"
  hairline: "1px"
components:
  button-primary:
    backgroundColor: "{colors.amarillo-seguridad}"
    textColor: "{colors.carbon}"
    rounded: "{rounded.none}"
    padding: "0.95rem 1.6rem"
    typography: "{typography.label}"
  button-primary-hover:
    backgroundColor: "#ffc63c"
    textColor: "{colors.carbon}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.hormigon}"
    rounded: "{rounded.none}"
    padding: "0.95rem 1.6rem"
  button-ink:
    backgroundColor: "{colors.carbon}"
    textColor: "{colors.hormigon}"
    rounded: "{rounded.none}"
    padding: "0.95rem 1.6rem"
---

# Design System: Ingeniería Alto Sur SPA

## Overview

**Creative North Star: "La lámina técnica"**

La portada se lee como una plancha sacada de la documentación de faena de la propia
empresa: campo de acero casi negro, hormigón claro, hairlines de 1 px y amarillo de
seguridad. Nada flota. Cada bloque está separado por una línea, no por una sombra, y
cada rótulo de dato está escrito en mono como si fuera una cota de plano.

El sistema existente —Barlow Condensed, Montserrat, IBM Plex Mono, dorado sobre
negro— se conserva porque ya está impreso en los banners aprobados del cliente. Lo que
se descartó es la plantilla industrial genérica: franjas de peligro como decoración,
tira de cifras suelta y tarjetas numeradas 01/02/03. La retícula, el corte diagonal
heredado del triángulo del logo y la inversión de campo (negro ↔ hormigón) hacen el
trabajo que antes hacían las tarjetas.

La fotografía es prueba, no decoración: sólo imágenes reales de faena, recortadas de
los banners del cliente, tratadas en el mismo amarillo/negro del resto de la plancha.

**Key Characteristics:**
- Campo partido: plancha negra contra hormigón claro, sin grises intermedios de fondo.
- Hairlines de 1 px como único separador; esquinas rectas.
- Corte diagonal a 10–14 % heredado del triángulo del logo, sólo en fotografía.
- Rótulos de dato en IBM Plex Mono, mayúsculas, tracking ancho.
- Cero sombras difusas: la profundidad viene del cambio de campo.

## Colors

Paleta de tres materiales: acero, hormigón y amarillo de seguridad.

### Primary
- **Amarillo de seguridad** (#f5b71d): color de marca y de acción. Botón primario, la
  palabra acentuada del titular, la regla que abre cada sección, el año del premio y
  la banda de cierre. Nunca se usa como fondo de bloques de texto largo.
- **Dorado oscuro** (#8a5c08): la misma familia para texto dorado sobre hormigón.
  Oscurecido desde #a76a14 para pasar 4.5:1 sobre el fondo claro.

### Neutral
- **Plancha** (#101315): campo de la portada y de las secciones oscuras.
- **Carbón** (#14171a): tinta del sistema compartido; texto sobre hormigón.
- **Acero** (#1e2226) / **Acero borde** (#3a4046): superficies y bordes del sitio
  interior.
- **Hormigón** (#f2f0eb) / **Hormigón sombra** (#e9e6df): fondo claro y su sombra.
- **Gris técnico** (#6b7075): prosa secundaria sobre claro.
- **Gris sobre negro** (#9aa1a6): prosa secundaria sobre plancha.

### Named Rules
**La Regla del Campo.** El fondo es negro o es hormigón; no hay grises de fondo. La
separación entre secciones se hace invirtiendo el campo, nunca con una sombra.

**La Regla del 10 %.** El amarillo ocupa menos de una décima parte de cualquier
pantalla, salvo la banda de cierre, que es su único bloque grande.

## Typography

**Display Font:** Barlow Condensed (con Arial Narrow)
**Body Font:** Montserrat (con Segoe UI)
**Label/Mono Font:** IBM Plex Mono (con Consolas)

**Character:** Condensada de cartel para los titulares, geométrica neutra para la
prosa, mono para todo lo que se lee como dato. La mezcla dice "plano de taller", no
"landing de agencia".

### Hierarchy
- **Display** (700, clamp 3–6rem, 0.86): sólo el titular de portada, en dos líneas
  apiladas, la segunda en amarillo.
- **Headline** (700, clamp 2–3.4rem, 0.94, mayúsculas): título de sección, máx. 18ch.
- **Title** (600, clamp 1.4–2rem, 1.02, mayúsculas): nombre de servicio en el índice.
- **Body** (400, 1rem, 1.7): prosa; 44–62ch de medida. Bajadas de portada a 1.03rem.
- **Label** (400, 0.7rem, 0.13–0.16em, mayúsculas): rótulos de dato, códigos ISO,
  caption de foto, enlaces de cierre.

### Named Rules
**La Regla del Rótulo.** IBM Plex Mono sólo para datos, códigos, cotas y etiquetas.
Nunca párrafos ni titulares.

**La Regla de la Kicker.** No hay antetítulo sobre ningún titular. La jerarquía empieza
en el H1 o en el H2.

## Layout

Contenedor de 1200 px con gutter `clamp(1.25rem, 4vw, 3rem)`. Ritmo vertical de
sección `clamp(4rem, 9vw, 7.5rem)`.

La portada es una retícula partida 1.15fr / 0.85fr (≈58/42): texto a la izquierda,
fotografía a la derecha, alineados al centro. Bajo el titular, la línea de datos en
mono cierra el bloque. Las secciones siguientes alternan campo: hormigón (servicios),
plancha (certificaciones y premio), hormigón (clientes), amarillo (cierre).

Responsive en cuatro cortes:
- **1040 px** — la navegación pasa a menú desplegable (antes se apretaba a los 900).
- **900 px** — la portada colapsa a una columna; la foto se sangra a los bordes y el
  corte diagonal se mueve a la esquina inferior izquierda.
- **760 px** — cada fila del índice de servicios pasa a dos columnas: código + nombre,
  y la descripción debajo.
- **520 px** — el muro de clientes pasa de 3 a 2 columnas.

## Elevation & Depth

El sistema de la portada es plano: no hay sombras en ningún estado. La profundidad la
dan la inversión de campo (plancha contra hormigón), las hairlines de 1 px y el
solapamiento del corte diagonal. La sombra del sistema compartido (`--shadow`) queda
reservada a las páginas interiores y no se usa aquí.

## Shapes

Esquinas rectas: `border-radius: 0` en la portada; 2 px en el sitio interior. Los
bordes son hairlines de 1 px en `rgba` del texto sobre su campo, no grises sólidos.

La geometría firma es el corte diagonal del triángulo del logo, aplicado en dos
lugares y en ningún otro: la esquina superior izquierda de la foto de portada
(`polygon(10% 0, 100% 0, 100% 100%, 0 100%)`) y el remate de la regla amarilla que
abre cada sección (`calc(100% - 10px)`). En móvil el corte de la foto se invierte a la
esquina inferior izquierda para no pelearse con el borde de pantalla.

## Components

### Buttons
- **Shape:** rectángulo duro, radio 0, padding `0.95rem 1.6rem`, label mono 0.8rem en
  mayúsculas.
- **Primary:** amarillo de seguridad con texto carbón. Hover: sube a #ffc63c (nunca
  oscurece: el texto oscuro necesita el fondo claro).
- **Ghost:** sólo borde de 0.28 de alpha sobre plancha, texto hormigón. Hover: borde y
  texto en amarillo.
- **Ink:** carbón sobre hormigón; se usa sobre la banda amarilla de cierre.

### Service index row
Fila de 4 columnas —código mono, nombre en display, descripción, flecha diagonal— con
hairline superior e inferior. Hover: fondo al 4.5 % de tinta y flecha que se desplaza
3 px en amarillo. En móvil la flecha desaparece y la descripción cae bajo el nombre.

### Record (certificación)
Columna sobre plancha separada por hairline vertical, con el código ISO en mono
amarillo, el nombre en display y una línea de prosa en gris sobre negro. La primera
columna va sin borde izquierdo.

### Client wall
Retícula de celdas con fondo hormigón y separación de 1 px. Los logos se estampan en
tinta (`grayscale(1) brightness(0.45)`) para que todos pesen igual; nunca se les pone
una placa blanca detrás.

### Navigation
Barra oscura con hazard de 8 px arriba, marca a la izquierda y enlaces en mayúsculas
0.82rem con tracking 0.06em. El enlace activo lleva subrayado amarillo. Bajo 1040 px
pasa a menú desplegable.

## Do's and Don'ts

### Do:
- **Do** separar bloques con hairlines de 1 px y cambio de campo.
- **Do** reservar el amarillo para la acción, la palabra acentuada y la regla de
  sección.
- **Do** escribir todo dato, código y etiqueta en IBM Plex Mono con tracking ancho.
- **Do** usar sólo fotografía real de faena del cliente, recortada y tratada.
- **Do** mantener las esquinas rectas y el corte diagonal como única geometría firma.

### Don't:
- **Don't** añadir sombras difusas ni bordes redondeados en la portada.
- **Don't** poner antetítulos o kickers sobre los titulares.
- **Don't** usar los banners con texto horneado como fondo a sangre.
- **Don't** devolver las franjas de peligro a la portada: el hazard vive sólo en el
  header y el footer del sitio.
- **Don't** poner tarjetas numeradas 01/02/03: el índice se codifica con letras A–D
  que coinciden con el catálogo real de servicios.
