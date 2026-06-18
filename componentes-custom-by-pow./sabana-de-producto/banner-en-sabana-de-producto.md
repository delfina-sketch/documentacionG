# 📌 Banner en sábana de producto

El **Banner en sábana de producto** es un componente desarrollado para enriquecer la experiencia de navegación en la grilla de productos de las categorías.\
Permite insertar banners publicitarios o comunicacionales dentro de la sábana, intercalados entre los productos, para destacar promociones, campañas o mensajes de marca.

Este componente brinda flexibilidad a nivel visual y de configuración, asegurando que los banners se adapten tanto a **desktop** como a **mobile**, con control sobre su tamaño, posición y frecuencia de repetición.

<figure><img src="../../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>



### Funcionalidades configurables

1. **Posición del banner**
   * Se puede elegir en qué parte de la sábana de productos aparecerá el banner
   * Ejemplo: Posición 3 (aparecerá el banner en la 3ra card), Posición 5 (aparecerá el banner en la 5ta card)
2. **Repetición del banner**
   * Opción de habilitar o deshabilitar la repetición.
   * Si está habilitada, el banner se repetirá con el intervalo definido en el punto anterior. Es decir, si la posición elegida fue "Posición 3" entonces **se imprimirá el mismo** banner cada 2 cards.
   * Ejemplo: Aparecerá el primer banner en la card nº 3 y luego en la card nº 6, nº 9, nº 12, etc.
3. **Cantidad de cards que ocupa el banner**
   * **Desktop:** se puede configurar para que el banner ocupe el espacio de **1, 2, 3 o 4 cards**.
   * **Mobile:** se puede configurar para que el banner ocupe el espacio de **1 o 2 cards**.
4. **Secuencia de banners por URL o template**
   * Es posible armar una **secuencia de banners específica para una URL en particular**, logrando así un layout diferenciado para cada landing de producto o campaña.
   * Alternativamente, se puede aplicar la configuración al **template general**, de modo que todas las landings que hereden ese template muestren el mismo diseño armado.
   * Esto se gestiona a través de la funcionalidad de **Versiones de VTEX Site Editor**, que permite guardar y aplicar diferentes configuraciones de banners.



### Paso a paso para su configuración desde Site editor

1. Acceder al administrador de VTEX.
2. Ingresar a **Storefront** → **Site Editor**.
3. Dirigirse a una sábana de productos. Por ejemplo, colocando "/new-in" en el buscador del site editor
4. Seleccionar el bloque llamado **"Gallery Banners"**

<figure><img src="../../.gitbook/assets/image (12).png" alt="" width="563"><figcaption></figcaption></figure>

5.  Al ingresar se verán todos los banners configurados. En caso de querer crear uno nuevo, hacer click en "Agregar:

    <figure><img src="../../.gitbook/assets/image (13).png" alt="" width="563"><figcaption></figcaption></figure>

    1. **"Banner":** para agregar el banner en la vista.
    2.  **"Banners para vista Secundaria":** cuando tiene una segunda vista en sabana. Deben tener en cuenta que deben cargar el tamaño adecuado para que se vea visualmente bien con los productos.

        <figure><img src="../../.gitbook/assets/Captura de pantalla 2026-01-15 a la(s) 5.49.22 p. m..png" alt="" width="294"><figcaption></figcaption></figure>
6. Para crear uno nuevo se deben completar los siguientes campos:

<figure><img src="../../.gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>

* **Banner a mostrar:** Imagen para cargar en <mark style="background-color:blue;">Desktop</mark>
* **Banner a mostrar en mobile:** Imagen para cargar en Mobile
* **URL de redirección:** URL en caso de requerir redirección
* **Texto alternativo del banner:** Alt text de la imagen. No se visualiza en el front.
* **Posición del banner:** Define en que nº de card se imprimirá por primera vez el banner dentro de la sábana en <mark style="background-color:blue;">Desktop</mark>, y por lo tanto, si la funcionalidad de repetición está activa, cada cuánto se volverá a imprimir el banner a lo largo de la sábana.
* **Posición del banner en mobile:** Idem campo anterior para modalidad <mark style="background-color:blue;">Mobile</mark>

{% hint style="warning" %}
**Importante:** Específicamente en <mark style="color:red;background-color:$danger;">**Mobile**</mark><mark style="color:red;background-color:$danger;">,</mark> las posiciones en las que se puede elegir un banner que ocupe <mark style="color:red;">**2 cards son posiciones impares**</mark> (Ej, 1, 3, 5, etc). Al tener como máximo 2 cards por linea en mobile, si elijo comenzar un banner de 2 cards en la posición 2 no se mostrará ya que se requiere pasar a la siguiente línea para cumplir esa configuración, y no es posible.
{% endhint %}

* **Tamaño que ocupa el banner:** Cantidad de cards que ocupará el banner en <mark style="background-color:blue;">Desktop</mark>
* **Tamaño que ocupa el banner en mobile:** Cantidad de cards que ocupará el banner en <mark style="background-color:blue;">Mobile</mark>

{% hint style="success" %}
En **Desktop** los banner pueden ocupar el lugar de 1, 2, 3 y hasta 4 cards de productos en sábana, mientras que en **Mobile** solo pueden ocupar el lugar de 1 o 2 cards de productos.
{% endhint %}

* **Repetir el banner:** Si se enciende, el banner configurado se repite a lo largo de la sábana respetando la posición elegida en el campo "Posición del banner". Si se encuentra apagado, solo aparecerá una sola vez y no se volverá a imprimir en la sábana
  * Ejemplo: Si la posición elegida fue "Posición 5" entonces **se imprimirá el mismo** banner cada 4 cards.&#x20;
  * Es decir, aparecerá el primer banner en la card nº 5 y luego en la card nº 10, nº 15, nº 20, etc.

<figure><img src="../../.gitbook/assets/Lucía Desgens&#x27;s Vídeo - Sep 3, 2025-VEED.gif" alt=""><figcaption></figcaption></figure>

* No olvidar seleccionar "Guardar" para aplicar cambios

### Configuración de banner por URL

Para armar una **secuencia de banners específica para una URL en particular** (teniendo así un layout diferenciado para cada landing de producto o campaña) se deben seguir los siguientes pasos:

1. Ingresar en la URL correspondiente, ejemplo "/new-in" > Seleccionar **"Versiones"**

<figure><img src="../../.gitbook/assets/image (15).png" alt="" width="563"><figcaption></figcaption></figure>

2. Seleccionar **"Nueva versión"**

<figure><img src="../../.gitbook/assets/image (16).png" alt="" width="161"><figcaption></figcaption></figure>

3. Completar la configuración correspondiente:

<figure><img src="../../.gitbook/assets/image (17).png" alt="" width="206"><figcaption></figcaption></figure>

* **Banners:** Agregar banners, posiciones, repetición etc, según se explicó en el paso 5 y 6 del punto anterior.
* **Visibilidad:** Definir Visibilidad de la versión creada
  * Activar ahora: queda activa a partir de que se selecciona "Guardar"
  * Programar una fecha de inicio: Se debe seleccionar día y horario a partir del cual comienza a regir la nueva versión
  * Programar una fecha de fin: Se debe seleccionar día y horario en el que dejará de mostrarse la versión creada
* **Aplica a:**
  * <mark style="background-color:blue;">Esta URL:  solamente se visualizarla el layaout de banner creado en la URL sobre la que se armó la configuración</mark>
  * Este template: se aplicará el layout de banner creeado en todas las landings que pertenezcan a ese template.

4. No olvidar seleccionar "Guardar" para aplicar cambios

### Tamaños de banner a utilizar

#### Desktop

* Banner que ocupa 1 card: 700px x 1128px
* Banner que ocupa 2 cards: 1420px x 1114px
* Banner que ocupa 3 cards: 2140px x 1110px
* Banner que ocupa 4 cards: 2860px x 1110px

### Mobile

* Banner que ocupa 1 card: 360px x 678px
* Banner que ocupa 2 cards: 746px x 678px
