# Desappego – cómo ponerla en marcha

La app necesita dos cosas, las dos gratis para una feria chica:
**Firebase** (guarda los datos y sincroniza los celulares) y un **lugar donde publicar** la página.

## 1. Crear el proyecto en Firebase
1. Entrá a https://console.firebase.google.com con una cuenta de Google.
2. **Agregar proyecto** → ponele un nombre (ej. "desapego") → podés desactivar Google Analytics.

## 2. Base de datos
1. Menú **Compilación → Firestore Database → Crear base de datos**.
2. Elegí **modo de producción** y una región cercana (ej. `southamerica-east1`).
3. Pestaña **Reglas** → borrá lo que haya, pegá el contenido de `firestore.rules` (carpeta `2 - Reglas de Firebase`) y tocá **Publicar**.

## 3. Ingreso (clave de organizadores)
1. **Compilación → Authentication → Comenzar**.
2. En **Método de acceso** activá **Anónimo** y **Correo electrónico/contraseña**.
3. Pestaña **Usuarios → Agregar usuario**:
   - Correo: `organizacion@desapego.app`
   - Contraseña: la **clave** que van a usar (mínimo 6 caracteres; no la escribas en este archivo).
4. Esa contraseña es la clave que se escribe en "Soy organizador/a". Para cambiarla, borrá ese usuario y creá otro con el mismo correo y la clave nueva.

## 4. Conectar la app
1. Engranaje ⚙️ → **Configuración del proyecto** → bajá a **Tus apps** → ícono web `</>` → registrá la app.
2. Copiá el bloque `firebaseConfig` y pegá cada valor en `config.js`, reemplazando los `PEGAR_AQUI`.
   (Estos datos no son secretos; la seguridad la dan las reglas del paso 2.)

## 5. Publicar la página (la forma más fácil)
1. La carpeta que se publica es `1 - App para Netlify` (tiene `index.html` y `config.js`).
2. Entrá a https://app.netlify.com/drop y **arrastrá esa carpeta**. Te da un enlace `https://….netlify.app`. Para publicar cambios más adelante, arrastrala en tu sitio → **Deploys**.
3. Volvé a Firebase → **Authentication → Configuración → Dominios autorizados → Agregar dominio** y pegá ese dominio (sin `https://`).
4. Ese enlace es la app. Podés generar un QR que lo abra y pegarlo en la feria.

> La cámara solo funciona con `https`, y la página no se puede abrir haciendo doble clic en el archivo: tiene que estar publicada.

## 6. Probar antes de la feria
- Con un celular generá un QR como persona; con otro entrá como organizador/a y escanealo.
- Dá cupones (marcando uno o más sectores), quitá cupones y, desde el celular de la persona, tocá "Consumir un cupón" y confirmá. Verificá que el número cambie al instante en ambos.
- Con dos personas, transferí cupones de una a otra escribiendo el código de la que recibe. Los cupones tienen que bajar en una y subir en la otra.
- Probá una clave incorrecta y la carga de datos con varias personas a la vez.

## Datos para analizar
Cada movimiento queda guardado con fecha y hora, código, rol, tipo (`give` dar, `take` quitar, `consume` consumir o `transfer` transferir), cantidad y saldo resultante. Al dar cupones se guardan también los **sectores** de lo que dejó la persona (uno o más entre Hogar y bazar, Libros y librería, Electrodomésticos y Placard circular; en el CSV aparecen juntos, por ejemplo `Hogar y bazar + Placard circular`), y en las transferencias el código de **destino**. La persona no ve los sectores. **No se guardan nombres** ni datos personales.
- En la pantalla de organización hay dos botones: **Movimientos (CSV)** y **Personas (CSV)**, que se abren en Excel o Google Sheets.
- También podés ver todo en Firebase → Firestore (colecciones `movements` y `people`).
- Si más adelante querés análisis más grandes, Firebase tiene una extensión para enviar los datos a BigQuery.

## Cuidados
- Compartí la clave solo con tus compañeros.
- Cuenta gratuita de Firebase: los límites diarios alcanzan de sobra para una feria.
