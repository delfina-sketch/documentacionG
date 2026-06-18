# 📌 Beneficios en carrito

Este componente permite mostrar de forma rápida en el carrito, los beneficios ofrecidos por la marca.\
La cantidad de beneficios, íconos y leyendas son **autoadministrables** por la marca desde un archivo json en el checkout.&#x20;

{% hint style="success" %}
La **cantidad mínima** de beneficios a configurar es de **2**, y como **máximo** se puede configurar **5** beneficios.
{% endhint %}

<figure><img src="../../.gitbook/assets/image - 2025-05-09T114834.135.png" alt=""><figcaption></figcaption></figure>

## Pasos para la configuración

1. Acceder al administrador de VTEX.
2. Ingresar por Configuración de la tienda > Storefront > Checkout
3. Seleccionar la ruedita azul de configuración

<figure><img src="../../.gitbook/assets/Ginebra burbuja 1.png" alt=""><figcaption></figcaption></figure>

3. Entrar a la pestaña "Código" y seleccionar el archivo llamado "beneficios.json"

<figure><img src="../../.gitbook/assets/image (20).png" alt=""><figcaption></figcaption></figure>

4. Se visualizarán dos lineas dentro del código:

* **"active":** puede tomar valores como "true" o false" según se desee que esté prendido o apagado el bloque en el carrito
* **"beneficios":** aparecerán todos los beneficios configurados. Cada uno de ellos tienen las siguientes lineas a completar:
  * **"image":**"/arquivos/envio-gratis-checkout.svg", --> _**URL de la imagen usada como ícono del beneficio**_
  * **"title":**"ENVÍO GRATIS", --> _**Se coloca el nombre que llevará el beneficio en producción**_
  * **"subtitle":**"superando $280.000" --> _**Leyenda que aparece acompañando el título, dando detalle o aclarando algo sobre el beneficio**_

{% hint style="danger" %}
IM**PORTANTE:** Respetar exactamente el formato para agregar nuevos beneficios
{% endhint %}

<figure><img src="../../.gitbook/assets/image (21).png" alt=""><figcaption></figcaption></figure>

