# 📌 Probador Virtual Probarte

Se instala la App de Probarte dentro del sitio de Ginebra, permitiendo acceder a dos funcionalidades distintas desde la card de producto en sábana y desde la ficha:

* Visualización 3D de productos
* Probador Virtual de productos a través de la cámara

<figure><img src="../../.gitbook/assets/image (146).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (147).png" alt="" width="375"><figcaption></figcaption></figure>

## Lógica y configuración

Para que se disponibilice la cucarda para acceder a estas funcionalidades en los productos que cuentan con visualización 3D o Probador virtual, se deben cumplir los siguientes requisitos:

* Activar la especificación llamada **"isProbarteActive" dejandola en "true" cuando un producto tenga alguna o ambas funcionalidades.**

<figure><img src="../../.gitbook/assets/image (150).png" alt=""><figcaption></figcaption></figure>

* Al activar la especificación se matchea el ID del producto de Vtex con el ID que carga Probarte

{% hint style="danger" %}
Es muy importante tener en cuenta que el ID que debe usar Probarte es el **ID de producto de Vtex** (NO de SKU).&#x20;

La especificación **"isProbarteActive"** se crea como especificación de producto
{% endhint %}

* Cuando la especificación está encendida, y los ID coinciden entonces debe figurar la cucarda "3D" tanto en la **sábana** como en la **ficha**

## Probarte en Sábana

* La cucarda "3D" se ubicó finalmente en la parte **inferior izquierda** para no solaparse con las cucardas de descuento actuales que tiene activas el sitio ubicadas en la esquina superior derecha _(luego con el desarrollo de cucardas autoadministrables podemos reajustar esa ubicación)_
* Al seleccionar la cucarda se abre un modal con las funcionalidades que tiene disponible el producto: 3D y/o Probador virtual
* **Visualización 3D:**
  * Aparece directamente el producto para manipular y visualizarlo en todos los ángulos

<figure><img src="../../.gitbook/assets/image (151).png" alt="" width="375"><figcaption></figcaption></figure>

* **Probador Virtual:**
  * Desktop Calzado: Aparece un código QR en el modal para escanear con el celular y luego desde la cámara "probarse" los zapatos
  * Desktop Anteojos: Se abre directamente la cámara desde la compu para probar los lentes en el rostro
  * Mobile Calzado y Anteojos: Se abre directamente la cámara (frontal o normal) para probarse lo anteojos o zapatos según corresponda.

<figure><img src="../../.gitbook/assets/image - 2025-04-10T160141.968.png" alt=""><figcaption></figcaption></figure>

## Probarte en Ficha

* La cucarda "3D" se ubica en la parte superior izquierda de la foto de producto
* Al seleccionar la cucarda se abre un modal con las funcionalidades que tiene disponible el producto: 3D y/o Probador virtual
* El funcionamiento de los botones es el mismo que  en sábana

{% hint style="warning" %}
Puede suceder que un producto tenga una sola de las funcionalidades. Probarte solo mostrará la que está disponible, y de esa manera solo se mostrará el botón correspondiente
{% endhint %}

<figure><img src="../../.gitbook/assets/image (148).png" alt=""><figcaption></figcaption></figure>
