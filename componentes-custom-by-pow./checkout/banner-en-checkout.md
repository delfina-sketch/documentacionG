# 📌 Banner en checkout

## Descripción

El Banner de Checkout es una imagen que aparece en la parte superior de la página de checkout, antes de que el usuario complete su compra.&#x20;

Su función principal es comunicar información relevante en un momento clave del proceso: puede usarse para destacar promociones activas, medios de pago disponibles, beneficios, o cualquier mensaje que la marca quiera resaltar.&#x20;

Admite una versión para escritorio y una para móvil.

<figure><img src="../../.gitbook/assets/image (196).png" alt=""><figcaption></figcaption></figure>

## Pasos para la configuración

La configuración se realiza editando el archivo JSON del checkout. Para eso:

1. Acceder al administrador de VTEX.
2. Ingresar por Configuración de la tienda > Checkout
3. Seleccionar la ruedita de engranaje de "Ginebra"

<figure><img src="../../.gitbook/assets/image (198).png" alt=""><figcaption></figcaption></figure>

4. Ingresar en la pestaña "Código" y en Archivos "banner-checkout.json"

<figure><img src="../../.gitbook/assets/image (199).png" alt=""><figcaption></figcaption></figure>

5. Se puede observar el siguiente código json:

```
{
  "active": false,
  "image": "/arquivos/banner-checkout-desk.png",
  "imageMobile": "/arquivos/banner-checkout-mobile.png",
  "alt": "Banner checkout",
  "link": ""
}
```

**Propiedades:**

* `active` — `true` para mostrar el banner, `false` para ocultarlo. Cuando está en `false`, no hace falta eliminar el resto de las propiedades.
* `image` — Ruta de la imagen para escritorio.
* `imageMobile` — Ruta de la imagen para dispositivos móviles.
* `alt` — Texto alternativo de la imagen (puede ser descriptivo o el nombre de la marca).
* `link` — URL a la que redirige el banner al hacer clic. Si no se quiere link, se deja vacío (`""`).
