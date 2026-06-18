# 📌 Carrusel de productos sugeridos

## Descripción

**“Carrusel de productos sugeridos”** permite mostrar en la ficha de producto (PDP) una selección de artículos complementarios, con el objetivo de incentivar la compra cruzada y ofrecer una experiencia de “completá tu look”.

\
Este módulo presenta un carrusel lateral (en desktop) o un bloque deslizable (en mobile), que expone los productos relacionados configurados previamente como productos **Accesorios** (ya que similares se usa para las variantes de color dentro del color picker)

{% hint style="warning" %}
En caso de que no haya productos asignados bajo estas relaciones, el componente **no se mostrará** en la ficha.
{% endhint %}

### **Funcionalidades y particularidades**

* El carrusel tomará los productos asociados en las categorías de relación:\
  **Accesorios**, **Sugerencia** o **Mostrar juntos**.\
  &#xNAN;_(La relación “Similares” se reserva exclusivamente para variantes de color dentro de la ficha de producto.)_
* Si no existen productos configurados bajo estas relaciones, el carrusel no se renderiza.
* Permite **editar el título del carrusel** (por ejemplo, “Completá tu look”, “Te puede interesar”, etc.).
* Desde el **Site Editor** será posible **activar o desactivar** el componente de forma individual por ficha de producto.

***

#### **Versión Desktop**

* El carrusel se ubica a la derecha de la ficha de producto, debajo de las secciones de especificaciones y composición.
* Se mostrarán hasta 4 productos visibles por vez.
* Si existen más de 4 productos asociados, aparecerán flechas de navegación en la parte superior derecha del módulo para permitir el desplazamiento lateral.
* Cada card de producto muestra imagen, nombre, precio y permite acceder al PDP del producto correspondiente.

<figure><img src="../../.gitbook/assets/image (8).png" alt="" width="563"><figcaption></figcaption></figure>

***

#### **Versión Mobile**

* El carrusel se ubica debajo de la leyenda de envío Same Day, antes de la sección de especificaciones.
* Se visualizarán los primeros productos de forma horizontal deslizable.
* Cuando existan 4 o más productos, el cuarto producto aparecerá parcialmente visible, insinuando la posibilidad de desplazarse para ver más ítems.
* La navegación se realiza mediante scroll horizontal táctil (sin flechas visibles).

<figure><img src="../../.gitbook/assets/image (5).png" alt="" width="320"><figcaption></figcaption></figure>

### **¿Cómo configurar productos para que aparezcan en el carrusel?**

1. Ingresar al Admin de Vtex > **Catálogo > Productos y SKUs**
2. Dentro de cada SKU bajar al bloque de **"Recomendaciones de cross-sell y up-sell"** y completar dentro de **Accesorios** los SKUs que necesitan que figuren luego como recomendación para completar el look del producto en ficha

{% hint style="info" %}
Luego desde el Site Editor es posible cambiar desde dónde tomar los productos, por lo que si se desea que se tome de "compra juntos", "sugerencias" u otros es posible administrarlo.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

## Pasos para la configuración del componente

1. Acceder al administrador de VTEX.
2. Ingresar a **Storefront** → **Site Editor**.
3. Dirigirse a una ficha de productos. Por ejemplo, colocando "/remera-randy-crudo/p" en el buscador del site editor
4. Seleccionar el bloque "Product information" > "All customizable blocks" > **"Carrusel productos sugeridos", o con el puntero seleccionar directamente el carrusel de la ficha.**

{% hint style="info" %}
Verán 2 bloques con el mismo nombre, el primero corresponde a Mobile y el segundo a Desktop
{% endhint %}

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

5. Al abrir el bloque se cuentan con los siguientes campos para completar y administrar:

<figure><img src="../../.gitbook/assets/image (4).png" alt="" width="143"><figcaption></figcaption></figure>

* **Mostrar componente**: Es posible prender o apagar el componente desde el switch
* **Mostrar título:** Es posible mostrar u ocultar el título del carrusel
* **Título de la sección:** Leyenda que se mostrará sobre el carrusel
*   **Tipo de recomendación:** Se debe seleccionar desde dónde se desea que tomen los productos que se mostrarán en el carrusel. Dentro de las opciones están:



    <figure><img src="../../.gitbook/assets/image (194).png" alt="" width="216"><figcaption></figcaption></figure>

{% hint style="info" %}
Actualmente está seteado **"Accesorios"**

Recordar que **"Productos similares"** se utiliza para mostrar las variantes de color en el color picker de la ficha.
{% endhint %}

* **Máximo de productos:** Cantidad de productos seteada para que se visualice como máximo en el carrusel.

6. Siempre guardar cambios
