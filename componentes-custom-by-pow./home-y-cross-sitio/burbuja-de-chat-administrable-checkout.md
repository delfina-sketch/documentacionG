# 📌 Burbuja de chat administrable - Checkout

## Descripción

Este componente permite administrar la URL a la cual redirije la burbuja de chat, y el ícono utilizado.

{% hint style="info" %}
Los cambios hechos en este componente se verán reflejados en la burbuja de chat de carrito y checkout. Para modificar la burbuja en home, sábana y ficha se debe acceder al  bloque correspondiente en el Site Editor.
{% endhint %}

### **Pasos para la configuración** <a href="#pasos-para-la-configuracion" id="pasos-para-la-configuracion"></a>

1. Ingresar a "Configuración de la tienda" > "Storefront" > "Checkout"
2. Seleccionar la ruedita azul de configuración

<figure><img src="../../.gitbook/assets/Ginebra burbuja 1.png" alt=""><figcaption></figcaption></figure>

3. Entrar a la pestaña "Código" y seleccionar el archivo llamado "whatsapp.json"

<figure><img src="../../.gitbook/assets/Ginebra burbuja 2.png" alt=""><figcaption></figcaption></figure>

4. Se visualizarán dos lineas dentro del código:
   1. **"whatsapp\_link":** se debe colocar la URL que redirige al contacto de wp deseado
   2. **"whatsapp\_icon":** se debe colocar la URL de la imagen que se desea usar como ícono, luego de la palabra <mark style="background-color:blue;">**/arquivos/**</mark>

{% hint style="warning" %}
A continuación se deja como ejemplo las que se encontraban configuradas por código antes de desarrollar el componente custom:
{% endhint %}

<figure><img src="../../.gitbook/assets/Ginebra burbuja 3.png" alt=""><figcaption></figcaption></figure>

### ¿Cómo copiar correctamente URL de imágenes para usar como ícono?

Para **modificar los íconos** que se usarán como burbuja, se deben seguir los siguientes pasos:

* Ingresar en Storefront  > Layout
* Hacer click en la carpeta CMS
* Seleccionar Files Manager > Imágenes
* Para añadir un nuevo ícono seleccionar el botón "Add" y luego "Browse for file" para buscar el archivo que necesitamos agregar
* Una vez añadido, copiar el nombre del archivo > Ejemplo: "whatsapp.png"
* Nos dirigimos al código correspondiente al beneficio, siguiendo los pasos del 2 al 4
* Pegamos el nombre del archivo copiado en el campo **"whatsapp\_icon"**, luego de **"arquivo/"**

<figure><img src="../../.gitbook/assets/image (129).png" alt=""><figcaption></figcaption></figure>

