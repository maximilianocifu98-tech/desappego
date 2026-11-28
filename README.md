# Desappego

App de la feria de desapego. Cada persona genera su QR, la organización le da cupones (marcando los sectores de lo que dejó) y la persona los consume o se los transfiere a otra.

- App publicada: https://desappego.netlify.app
- Base de datos: Firebase, proyecto `feria-desapego`

## Qué hay en cada carpeta

| Carpeta | Qué tiene |
|---|---|
| `1 - App para Netlify` | La app (`index.html` y `config.js`). Es lo único que se publica. |
| `2 - Reglas de Firebase` | `firestore.rules`, las reglas de seguridad de la base de datos. |
| `3 - Guías` | `LEEME.md`: cómo se armó todo desde cero y qué datos se guardan. |

## Cómo se hacen cambios

1. Entrá a [claude.ai/code](https://claude.ai/code) con tu cuenta, elegí este repositorio y pedile a Claude el cambio.
2. Claude lo guarda en una rama aparte y abre un *pull request*. Netlify arma una **vista previa** con un enlace para probarlo sin tocar la app de la feria.
3. Si está bien, en GitHub tocá **Merge pull request**. En uno o dos minutos Netlify lo publica solo en desappego.netlify.app.
4. Recargá la app en los celulares.

Avísense antes de cambiar algo grande, para no tocar lo mismo al mismo tiempo.

## Cuando cambian las reglas de Firebase

Netlify publica la app, pero **no las reglas**. Si un cambio toca `2 - Reglas de Firebase/firestore.rules`:

1. Esperá a que Netlify publique la app nueva.
2. Abrí `firestore.rules` y copiá todo.
3. En Firebase → Firestore → **Reglas**, pegalo encima de lo que hay y tocá **Publicar**.
4. Recargá la app en los celulares.

## Volver a una versión anterior

En Netlify → **Deploys**, abrí un deploy anterior y tocá **Publish deploy**. Si ese cambio también tocó las reglas, pegá en Firebase las reglas de esa versión (en GitHub, desde el historial del archivo `firestore.rules`).
