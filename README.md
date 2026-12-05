# Factura electrónica para asesorías

Sitio estático de la landing. Se publica en GitHub Pages desde este repositorio (`main`, raíz).

Mientras no se publique (previsto el 17 de diciembre de 2026, con visto bueno):

- Todas las páginas llevan `<meta name="robots" content="noindex">`.
- El NIF y el domicilio del aviso legal quedan como `[PENDIENTE]`.
- No hay fichero `CNAME` ni dominio propio. La URL de prueba es `https://jchilan.github.io/asesorias/`.
- No hay analítica, ni cookies, ni scripts o fuentes de terceros.

Los enlaces internos son relativos (`index.html`, `gracias.html`, `styles.css`, etc.). Funcionan en la URL de prueba y, más adelante, en la raíz de `asesorias.stackpodium.com`. GitHub Pages sirve `gracias.html` en `/gracias`, que es la URL de éxito ya configurada en Stripe.

El día de publicación, con visto bueno: en Namecheap, CNAME con host `asesorias` y valor `jchilan.github.io`; en el repo, un fichero `CNAME` con `asesorias.stackpodium.com`; en GitHub Pages, dominio personalizado y HTTPS forzado; quitar `noindex` y completar los datos legales.
