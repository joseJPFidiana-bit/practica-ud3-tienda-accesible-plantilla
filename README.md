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
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |
| 11 | | | | |
| 12 | | | | |
| 13 | | | | |
| 14 | | | | |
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
- Problemas que la herramienta **no** detectó y que encontraste tú (indica cuáles y cómo los encontraste):
    -El moverte por la pagina con el tab no tiene un foco que indique por donde vas.    
    -Al hacer zoom al 200% aparece una barra para dezplazamiento lateral

## 4. Pruebas manuales

(Marca con una X lo que has comprobado y anota qué has visto.)

- [x] Recorrer la página solo con el teclado (Tab, Mayús+Tab, Enter y Espacio):
- [x] Ampliar la página al 200 % y a 400 % (ancho equivalente de 320 px):
- [ ] Probar el formulario con errores (vacío y con un correo sin @):
- [ ] Escuchar la página con un lector de pantalla (Orca en Linux, NVDA en Windows) durante al menos un minuto:

## 5. Reflexión

1. ¿Qué mejora crees que beneficia a más tipos de usuarios? Razónalo:
2. ¿Por qué un `<div onclick="...">` no equivale a un `<button>`? Pon al menos tres diferencias:
3. ¿Qué no puede detectar una herramienta automática y por qué sigue siendo necesaria la revisión manual?
4. ¿Qué nivel de conformidad WCAG (A, AA o AAA) crees que cumple ahora la página? ¿Qué más comprobarías para afirmarlo?
