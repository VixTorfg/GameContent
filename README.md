# `content/` — contenido del CDN (PLAN Parte 1)

Ficheros JSON estaticos que sirve el CDN. Solo lectura publica por HTTP; para
escribir hay que autenticarse en la cuenta del propietario del repo/CDN.
**Nunca hay credenciales aqui ni en la app.**

> El PLAN recomienda mover esto a un repo separado (`deck-content`) para
> desacoplar contenido de codigo. Mientras tanto vive aqui; migrar solo cambia
> `CDN_BASE_URL` en `src/config/config.ts`.

## Estructura

```
catalog.json        indice de mazos (URL fija)   -> metadatos, sin palabras
events.json         featured, ofertas, banners (URL fija)
decks/              un fichero por mazo y version: animales-v2.json
assets/             (opcional) iconos de mazos que no van en el bundle
```

## Flujo para anadir un mazo (sin release de la app)

1. Subir `decks/<id>-v1.json`.
2. Anadir su entrada en `catalog.json` (con `version` y `url`).
3. Subir el catalogo. La app lo descubre en la siguiente sincronizacion.

## Flujo para editar un mazo

1. Incrementar `version` dentro del fichero.
2. Renombrar a `-vN`.
3. Actualizar `version` y `url` en la entrada del catalogo.

La app detecta `remote_version > local_version` y ofrece la actualizacion.
