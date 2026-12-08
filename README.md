# Olivar de la Sierra · Práctica UD3 (accesibilidad de una tienda online)

Nombre y apellidos: José Jiménez Prieto

## Enlaces

- Repositorio: https://github.com/joseJPFidiana-bit/practica-ud3-tienda-accesible-plantilla.git
- Página publicada (GitHub Pages):

## 1. Las 15 mejoras

Rellena una fila por cada mejora que apliques. En «Dónde» indica el fichero y el elemento (por ejemplo, `index.html`, etiqueta `<html>`). En «Por qué» explica el problema y a qué usuarios afecta, con tus palabras.

| Nº | Dónde | Qué he cambiado | Criterio WCAG (nº y nivel) | Por qué (problema y a quién ayuda) |
|----|-------|-----------------|----------------------------|-------------------------------------|
| 1 |index.html <html> | añadi lang="es" | 3.1.1 Idiomna de la pagina (A) | Sin idioma, el lector de pantalla leia el español con pronuncacion inglesa y no se entendía . Ayuda a personas ciegas o con baja vision |
| 2 | index.html <title> | Cambie 'Document' por un titulo mas adecuado | 2.4.2 Titulado de paginas (A) | Una pestaña llamada "Document" no dice nada. Ayuda aquien usa lector de pantalla y a quien pueda tener muchas pestañas abiertas |
| 3 | index.html, <img> del logo y de los 3 productos | Alt descriptivo en los productos y "Olivar de la Sierra, ir al inicio" en el logo (antes ponía "logo.png"). | 1.1.1 Contenido no textual (A) | El lector leía el nombre del fichero o no decía nada. Ayuda a personas ciegas. |
| 4 | index.html, cabecera, menú, contenido y pie | Sustituí los div por header, nav, main y footer. | 1.3.1 Información y relaciones (A) | Sin zonas, un lector de pantalla no puede saltar al menú o al contenido. Ayuda a personas ciegas. |
| 5 | index.html, títulos | El título principal pasó de div a h1, las secciones de h4 a h2 y los productos a h3 | 1.3.1 Información y relaciones (A) | El esquema estaba roto y se saltaba niveles. Ayuda a quien navega por títulos con lector de pantalla. |
| 6 | index.html, inicio del <body> | Añadí un enlace "Saltar al contenido" que aparece al recibir foco. | 2.4.1 Evitar bloques (A) | Había que pasar por el logo y 4 enlaces en cada página. Ayuda a quien usa teclado y a personas con movilidad reducida. |
| 7 | index.html, enlaces "haz clic aquí" y "Más información" | Texto claro ("Descargar el catálogo completo") y texto oculto con el nombre del producto en cada "Más información". | 2.4.4 Propósito de los enlaces (en contexto) (A) | Fuera de su frase no se entendía a dónde llevaban. Ayuda a quien lista los enlaces con lector de pantalla. |
| 8 | estilos.css, *:focus | Quité outline: none y añadí :focus-visible con un contorno oscuro. | 2.4.7 Foco visible (AA) | Con Tab no se veía dónde estaba el foco. Ayuda a quien navega con teclado. |
| 9 | estilos.css, colores del texto, enlaces, precio, botón, pie y bordes | Tonos más oscuros (texto #595959, enlaces #5F6F1E, precio #8A5A00, texto del botón #2B3318, bordes #767676). | 1.4.3 Contraste (AA) y 1.4.11 Contraste no textual (AA) | El gris #999 sobre blanco tenía contraste de unos 2,8:1. Ayuda a personas con baja visión o daltonismo y a quien usa el móvil al sol. |
| 10 | index.html, meta viewport | Quité maximum-scale=1 y user-scalable=no | 1.4.4 Cambio de tamaño del texto (AA) | Impedía ampliar con el móvil. Ayuda a personas con baja visión. |
| 11 | estilos.css, anchos en px y tamaños de letra fijos | max-width, flex-wrap, rem, interlineado relativo y una media query para móvil. | 1.4.10 Reflow (AA) | Al 400 % o a 320 px había que desplazarse en horizontal. Ayuda a personas con baja visión. |
| 12 | index.html, tabla de envío | Añadí caption, thead, th scope="col" y th scope="row" en lugar de td. | 1.3.1 Información y relaciones (A) | El lector no sabía a qué zona, plazo o precio correspondía cada celda. Ayuda a personas ciegas. |
| 13 | index.html, botones "Añadir al carrito" y "Enviar mensaje" | Cambié los div onclick por button (el de enviar es type="submit"). | 2.1.1 Teclado (A) y 4.1.2 Nombre, función, valor (A) | Un div no recibe foco, no se activa con Enter o Espacio y no se anuncia como botón. Ayuda a quien usa teclado o lector de pantalla. |
| 14 | index.html, campos del formulario | label for visible en cada campo, type="email" y type="tel", y autocomplete. | 1.3.1 (A), 3.3.2 Etiquetas o instrucciones (A) y 1.3.5 Identificar el propósito (AA) | El placeholder desaparece al escribir y el lector no anunciaba el nombre del campo. Ayuda a personas ciegas, con problemas de memoria o con dificultades motrices |
| 15 | | | | |

## 2. Retos extra (opcional)

| Reto | Qué he hecho | Criterio WCAG | Por qué |
|------|--------------|---------------|---------|
| A | | | |
| B | | | |

## 3. Auditoría automática (antes y después)

Herramienta utilizada (axe DevTools, WAVE o Lighthouse):

- Resultado **antes** de mis cambios (nº de errores o puntuación):
    Una puntuacion de 58 en accesibilidad
- Resultado **después** de mis cambios:
    Una puntuacion de 100 en accesibilidad
- Problemas que la herramienta **no** detectó y que encontraste tú (indica cuáles y cómo los encontraste):
    -El moverte por la pagina con el tab no tiene un foco que indique por donde vas , se saltan algunas opciones y para llegar al contenido tienes que hacer varios saltos
    -Al hacer zoom al 200% aparece una barra para dezplazamiento lateral
    -El titulo de la pagina es document
    -En el formulario si tienes un fallo se pone en rojo los campos obligatorios pero no te dice en cual tienes la equivocacion
## 4. Pruebas manuales

(Marca con una X lo que has comprobado y anota qué has visto.)

- [x] Recorrer la página solo con el teclado (Tab, Mayús+Tab, Enter y Espacio): El moverte por la pagina con el tab no tiene un foco que indique por donde vas , se saltan algunas opciones y para llegar al contenido tienes que hacer varios saltos
- [x] Ampliar la página al 200 % y a 400 % (ancho equivalente de 320 px): Al hacer zoom al 200% aparece una barra para dezplazamiento lateral
- [x] Probar el formulario con errores (vacío y con un correo sin @): si se deja vacio te avisa de hay error , pero si el correo lo dejas sin @ te deja enviarlo
- [x] Escuchar la página con un lector de pantalla (Orca en Linux, NVDA en Windows) durante al menos un minuto: El lector leia los nombres de los ficheros o directamente no decia nada

## 5. Reflexión

1. ¿Qué mejora crees que beneficia a más tipos de usuarios? Razónalo: 
- El contraste de color. Ayuda a personas con baja visión, daltonismo y mayores, y también a cualquiera que use el móvil al sol o con poco brillo.
2. ¿Por qué un `<div onclick="...">` no equivale a un `<button>`? Pon al menos tres diferencias: 
- El `<div>` no recibe foco con Tab ni se activa con Enter o Espacio, y el `<button>` sí.
- El lector de pantalla no anuncia el `<div>` como botón, y el `<button>` se anuncia con su rol y nombre.
- En un formulario, el `<button type="submit"> `envía el formulario sin código extra y se puede deshabilitar. El `<div>` no.
3. ¿Qué no puede detectar una herramienta automática y por qué sigue siendo necesaria la revisión manual?
Una herramienta automática solo comprueba reglas que se pueden medir con código: si existe un alt, si hay lang, si una etiqueta está asociada a un campo o si el contraste baja de un número y por eso es necesaria la revision manual por que la herramienta no puede juzgar si el contenido tiene sentido para una persona.
4. ¿Qué nivel de conformidad WCAG (A, AA o AAA) crees que cumple ahora la página? ¿Qué más comprobarías para afirmarlo?
Creo que la página cumple el nivel AA, porque he corregido los criterios A y los AA que tocaban (contraste, foco, reflow y zoom). 
Para afirmarlo comprobaría lo siguiente:

- Volver a pasar axe, WAVE o Lighthouse y el validador del W3C.
- Probar con teclado, zoom al 200 % y 400 %, lector de pantalla y un móvil real.
- Revisar el contraste de todos los estados y el espaciado de texto.
