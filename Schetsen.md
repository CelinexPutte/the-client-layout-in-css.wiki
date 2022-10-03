# Basis grid

![basic-layout-grid](https://user-images.githubusercontent.com/112859814/193560276-34500e38-c411-484b-91bf-5ef3602d2bc2.jpg)

Eigenlijk heb ik voor alle grids dezelfde methode gebruikt.

`body {`
        `display: grid;`
        `grid-template-columns: 1fr 3fr;`
        `grid-template-rows: 1fr 3fr 1fr;`
        `grid-template-areas:`
          `"hoofd hoofd"`
          `"menu inhoud"`
          `"voet voet";`
        `gap: 0.5em;`
        `padding: 0.5em;`
        `margin: 0 auto;`
        `max-width: 20em;`
        `height: 100vh;`
      `}`

      `header {`
        `grid-area: hoofd;`
      `}`

      `nav {`
        `grid-area: menu;`
      `}`

      `main {`
        `grid-area: inhoud;`
      `}`

      `footer {`
        `grid-area: voet;`
      `}`

# Advanced grid

## Grid 1

## Grid 2

## Grid 3

## Grid 4

## Grid 5

## Grid 6

## Grid 7

## Grid 8

## Grid 9