# Ridgeline Roofing — Landing Page

Página de aterrizaje de una sola página para un contratista de techado.
HTML + CSS + JavaScript en **un solo archivo**. Sin build, sin npm, sin dependencias.

---

## Cómo verla

Haz doble clic en `index.html`. Se abre en cualquier navegador. Eso es todo.

## Cómo editarla

Ábrela con VS Code, Sublime, Notepad++ o cualquier editor de texto.
El archivo está dividido en tres bloques claramente marcados con comentarios:

| Bloque | Dónde está | Qué contiene |
|---|---|---|
| Estilos | `<style>` al inicio | Todos los colores, tipografías y layout |
| Contenido | `<main>` … `</footer>` | Los 13 bloques de la página, en orden de scroll |
| Comportamiento | `<script>` al final | Verificador de ZIP, contadores, validación del formulario |

### Cambiar los colores
Todo el sistema de color vive en variables CSS al principio del `<style>`.
Cambia un valor ahí y cambia en toda la página. No hay colores sueltos en el resto del archivo.

```
--copper:  #C2410C    /* color de los botones de acción */
--slate:   #12181F    /* fondo de las secciones oscuras */
--bone:    #F7F4EF    /* fondo general */
```

Hay tres bloques de variables: el primero es el tema claro, los otros dos
son el tema oscuro (uno para la preferencia del sistema y otro para la
elección manual). Si cambias un color, cámbialo en los tres.

---

## Lo que HAY QUE reemplazar antes de publicar

### Datos del negocio — busca y reemplaza en todo el archivo

| Buscar | Reemplazar por |
|---|---|
| `Ridgeline Roofing Co.` | Nombre real del negocio |
| `(816) 555-0142` | Teléfono real (aparece 7 veces) |
| `+18165550142` | El mismo teléfono en formato de enlace `tel:` |
| `hello@example.com` | Correo real |
| `[STREET ADDRESS]` | Dirección |
| `[NUMBER]` | Números de licencia (3 lugares en el pie) |
| `[DATE]` | Fecha en que vence la promoción |

**IMPORTANTE:** el teléfono `(816) 555-0142` es un número FICTICIO.
Los números que empiezan con 555 están reservados para ficción y no existen.
Si no lo cambias, nadie puede llamar.

### Imágenes

Todas las imágenes son marcadores dibujados con CSS. Hay que reemplazarlas:

1. **Foto principal (hero).** Busca `hero-shingles` en el `<style>`.
   Reemplaza ese bloque por tu foto:
   `background-image: url('img/hero.jpg'); background-size: cover; background-position: center;`
   Recomendado: 1920x1200 px, formato WebP o JPG optimizado (menos de 250 KB).

2. **8 fotos de galería.** Busca `gal-item` en el HTML. Cada una tiene un
   comentario indicando exactamente qué pegar:
   `<img src="img/proyecto-1.jpg" alt="Descripción" loading="lazy" width="800" height="600">`
   No quites `width` y `height`: sin ellos la página "salta" mientras carga.

3. **3 fotos de testimonios.** Hoy son iniciales dentro de un círculo (`tst-av`).
   Una cara real convierte mucho mejor.

4. **5 logos de certificación.** La barra de confianza usa categorías genéricas
   ("Manufacturer Certified", "BBB Accredited") a propósito.
   Pon ÚNICAMENTE las certificaciones que el negocio realmente tenga.

### Datos que hay que verificar

- Los contadores animados: 26 años, 4,200 techos, 1,800 reclamos, 4.9 estrellas.
- El "380+ reseñas".
- **Los 3 testimonios están inventados.** Son plantillas de estructura.
  Reemplázalos por reseñas reales, con permiso de la persona.
- El rango de precio `$11,000-$18,000` y el ejemplo de `$340/mes`.

### Área de servicio (códigos postales)

En el `<script>`, cerca del comentario "Service-area check":

```
var AREA_CORE = ['640', '641', '660', '661', '662'];
var AREA_EDGE = ['644', '645', '646', '650', '664', '665', '666'];
```

`AREA_CORE` = zona de servicio normal. `AREA_EDGE` = "vamos si el trabajo lo justifica".
Cualquier otro código postal recibe un mensaje de referido.

Ajusta estos prefijos al área real. Ojo: `665` incluye Manhattan, Kansas,
que está a unas 2 horas de Kansas City — probablemente haya que quitarlo.

---

## Lo que falta conectar (trabajo de programador)

Hay dos puntos marcados con `TODO` en el `<script>`:

1. **Envío del formulario.** Hoy el formulario valida los campos y muestra la
   pantalla de éxito, pero NO envía los datos a ningún lado. Busca
   `console.log('Lead captured:', payload)` y reemplázalo por un `fetch()`
   al CRM, a Formspree, a un webhook de Zapier, o a lo que se use.
   El objeto `payload` ya viene armado con los 6 campos.

2. **Analítica.** Hay 8 botones marcados con `data-track`. Busca
   `console.log('track:', el.dataset.track)` y reemplázalo por
   `gtag()`, `fbq()` o `dataLayer.push()`.

---

## Antes de lanzar en Estados Unidos

El texto legal debajo del formulario menciona el consentimiento para
mensajes de texto, pero **eso no basta para cumplir la ley TCPA**.
Hace falta una casilla de verificación explícita, desmarcada por defecto,
antes de enviar SMS promocionales. Que lo revise un abogado.

También conviene una revisión de accesibilidad: los sitios comerciales
en EE. UU. reciben demandas por accesibilidad con frecuencia. La página
ya se construyó con HTML semántico, contraste verificado (WCAG 2.1 AA),
navegación por teclado y textos alternativos, pero una auditoría formal
es barata comparada con una demanda.

---

## Cómo publicarla

Es un archivo estático. Sirve cualquier hosting:

- **Netlify Drop** — arrastra la carpeta a netlify.com/drop. Gratis, 30 segundos.
- **Cloudflare Pages / Vercel** — igual de simple, gratis.
- **Hosting tradicional (cPanel/FTP)** — sube `index.html` a `public_html/`.
- **WordPress** — se puede portar, pero pierde la ventaja de no tener dependencias.

La página pide las tipografías a Google Fonts. Si no hay internet o el
hosting bloquea ese dominio, se ven fuentes de respaldo y todo sigue
funcionando; solo cambia el aspecto.

---

## Notas técnicas

- Soporta tema claro y oscuro automáticamente, según la preferencia del sistema.
- Responsive desde 320 px. Barra fija de acción en móvil (llamar / cotizar).
- Respeta `prefers-reduced-motion` para quien tenga las animaciones desactivadas.
- Verificado sin errores de JavaScript, sin desbordes horizontales
  y sin fallos de contraste en 1440 px y 390 px.
