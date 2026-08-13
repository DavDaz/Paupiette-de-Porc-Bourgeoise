# Paupiette de Porc Bourgeoise

Proyecto web para presentar de forma clara, atractiva y académica la receta **Paupiette de Porc Bourgeoise**.

La propuesta consiste en una página editorial de una sola vista, inspirada en un cuaderno culinario francés contemporáneo. No se plantea como una aplicación de costeo ni como un recetario con múltiples platos.

## Estado del proyecto

El proyecto cuenta con una presentación editorial final implementada en Astro. La página reúne la receta estandarizada para tres porciones, la elaboración, una propuesta visual de emplatado y una bibliografía breve.

La única fuente original recibida es un conjunto de imágenes almacenado en:

```text
doc/para la pagina  web/
```

Estas imágenes contienen bocetos, ingredientes, tablas de costos y referencias visuales que acompañan el desarrollo del proyecto.

## Objetivo de la página

La página organiza el contenido como una presentación gastronómica profesional:

1. Portada del plato.
2. Ficha general de la preparación.
3. Descripción o concepto gastronómico.
4. Ingredientes para tres porciones, agrupados por componente.
5. Elaboración completa.
6. Presentación o emplatado final.
7. Créditos y fuentes.

## Dirección visual

El concepto propuesto es **“Cuaderno culinario francés contemporáneo”**:

- Fondo marfil o crema.
- Tipografía serif elegante para títulos.
- Paleta de vino oscuro, terracota y verde salvia.
- Composición editorial con suficiente espacio en blanco.
- Ilustraciones y pequeños rótulos técnicos.
- Diseño adaptable a computadoras, tabletas y teléfonos.

## Criterios de contenido

- El contenido relacionado con Spotify se considera accidental y será descartado.
- El boceto de video no se utilizará mientras no exista un archivo o enlace verificable.
- Los costos no se presentarán como definitivos sin confirmar su moneda y sus valores.
- La receta está estandarizada para tres porciones; no se publican costos ni cálculos de moneda.
- La ilustración es una representación visual del plato, no una fotografía.

## Documentación

| Documento | Contenido |
|---|---|
| [`investigacion-proyecto-web.md`](investigacion-proyecto-web.md) | Análisis del material original y de las pantallas inferidas. |
| [`propuesta-pagina-web.md`](propuesta-pagina-web.md) | Concepto visual, estructura recomendada y criterios para construir la página. |
| `doc/para la pagina  web/` | Imágenes originales recibidas como referencia. |

## Desarrollo local

Requiere Node.js 22.12 o posterior.

```bash
npm install
npm run dev
```

Para comprobar tipos y generar la versión estática:

```bash
npm run build
```

## Alcance

La entrega se concentra en la presentación culinaria de una única receta. Los materiales originales se preservan como referencia y no se modifican.
