# Notas para Claude

- Quienes trabajan en este proyecto no son programadoras. Explicá en español rioplatense (voseo), paso por paso y sin jerga.
- La app es una sola página: `1 - App para Netlify/index.html` (HTML, CSS y JS en un archivo) y `config.js` (datos públicos de Firebase; no son secretos).
- Netlify publica solo la carpeta `1 - App para Netlify` (ver `netlify.toml`) cada vez que cambia `main`. Trabajá en una rama y abrí un pull request para que haya vista previa antes de publicar.
- Las reglas `2 - Reglas de Firebase/firestore.rules` **no** se publican solas. Si las cambiás, avisá que hay que pegarlas en Firebase → Firestore → Reglas después de que Netlify publique la app.
- La app y las reglas tienen que coincidir: roles (`ROLES`), sectores (`SECTORS`) y los campos que se guardan en `people` y `movements`. Si cambiás uno, cambiá el otro.
- Las transferencias guardan en las dos fichas (`people`) el id del movimiento en el campo `tx`, para que las reglas comprueben que lo que se resta es lo mismo que se suma. No rompas ese mecanismo.
- No escribas la clave de organización en ningún archivo: la app publicada la puede leer cualquiera.
- Probá los cambios sin tocar la base real (por ejemplo, reemplazando Firebase por uno falso en memoria). No crees datos de prueba en el proyecto `feria-desapego` sin avisar.
