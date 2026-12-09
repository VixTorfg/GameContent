# GameContent — contenido del juego (CDN)

Ficheros JSON estaticos que consume la app. **No hay servidor ni logica remota**:
publicar contenido es hacer push a este repo, y GitHub lo sirve por HTTP.

Repo de la app (privado): `VixTorfg/PartyGame`.

## Estructura

```
catalog.json        indice de mazos (URL fija) -> metadatos, sin palabras
events.json         featured, ofertas, banners (URL fija)
decks/              un fichero por mazo y version: animales-v1.json
assets/             (opcional) iconos de mazos que no van en el bundle
```

## URLs publicas

```
https://raw.githubusercontent.com/VixTorfg/GameContent/main/catalog.json
https://raw.githubusercontent.com/VixTorfg/GameContent/main/events.json
https://raw.githubusercontent.com/VixTorfg/GameContent/main/decks/animales-v1.json
```

La app solo conoce la base (`CDN_BASE_URL` en `src/config/config.ts` del repo de
la app); las rutas de `catalog.json` son relativas a ella.

`raw.githubusercontent.com` responde con `Cache-Control: max-age=300`, asi que un
cambio recien publicado puede tardar hasta 5 minutos en verse.

## Modelo de seguridad

Lectura publica: cualquiera con la URL puede ver el contenido. Asumido.
Escritura: solo con las credenciales de la cuenta propietaria. **Nunca** debe
existir un token de escritura en la app ni en ningun repo.

## Publicar un mazo nuevo

1. Anadir `decks/<id>-v1.json`.
2. Anadir su entrada en `catalog.json` (con `version` y `url`).
3. `git add . && git commit -m "..." && git push`.

Sin release de la app: se descubre en la siguiente sincronizacion del catalogo.

## Actualizar un mazo existente

1. Incrementar `version` dentro del fichero (entero creciente: 1 -> 2).
2. Renombrar el fichero a `-vN` (`animales-v2.json`).
3. Actualizar `version` y `url` en su entrada de `catalog.json`.
4. Commit y push.

No borres la version anterior: si alguien la esta descargando en ese momento,
evitas un 404. La app detecta `remote_version > local_version` y ofrece la
actualizacion.

## Validar antes de publicar

Desde este repo:

```bash
node validate.mjs
```

Dice `OK` o lista cada error por fichero, y sale con codigo 1 si algo falla.
Usa los schemas de la app, asi que necesita el repo de la app en `../PartyGame`
(o su ruta en `APP_DIR`) con `pnpm install` hecho. Ademas del schema comprueba
la coherencia catalogo <-> mazo, las urls `-vN`, que los mazos de
`events.json` existan, los rangos de fechas y que la imagen del banner exista.

Tambien desde el repo de la app, con este repo clonado como carpeta hermana
(`../GameContent`) o indicado con `CONTENT_DIR`:

```bash
pnpm test
```

Valida los tres ficheros contra los schemas de `src/types/content/`: numeracion
de cartas, `cardCount`, duplicados, ids unicos y coherencia catalogo <-> mazo.
