# `decks/` — ficheros de mazo

Un JSON por mazo y version: `<id>-v<version>.json` (`animales-v1.json`). La
version es un **entero creciente** que empieza en 1: cada publicacion la sube,
y la app detecta actualizacion con `remoteVersion > localVersion`.

```json
{
  "id": "animales",
  "name": "Animales",
  "version": 1,
  "theme": "Naturaleza",
  "subtheme": "Fauna del mundo",
  "description": "Bichos de tierra, mar y aire.",
  "language": "es",
  "cardCount": 40,
  "aesthetics": {
    "colorPrimary": "#2E7D32",
    "colorSecondary": "#A5D6A7",
    "colorText": "#F1F8E9",
    "emoji": "🦁"
  },
  "cards": [
    { "number": 1, "content": "León" },
    { "number": 2, "content": "Elefante" }
  ]
}
```

Reglas que valida el schema (`src/types/content/decks.ts`):

- `cards.length === cardCount`.
- Las cartas van numeradas `1..N` sin huecos ni saltos.
- Sin contenidos repetidos (comparando sin acentos ni mayusculas).
- El objeto es estricto: una clave de mas es un error, no se ignora.

Lo comercial (`premium`, `priceCoins`, `difficulty`) **no** va aqui, sino en la
entrada del catalogo, para poder cambiar precios sin republicar el contenido.

`pnpm test` valida todos estos ficheros contra el schema antes de subirlos.
