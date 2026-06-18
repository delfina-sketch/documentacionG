# 📌 App: Orden de productos en sábana por puntuación

## Introducción

Se desarrolló una aplicación **custom en VTEX** para Ginebra que permite **reordenar productos en las categorías y colecciones** de forma intuitiva, según las necesidades de la marca.\
Esta mejora aplica tanto para **desktop como para mobile** y permite que el ordenamiento definido por la marca se refleje automáticamente en la sábana de productos correspondiente.

👉 La app se encuentra dentro del Admin de VTEX en:\
**Storefront > Custom app > Orden Gallery**

***

### Funcionalidades principales

* Reordenar productos de **categorías** o **colecciones**.
* Mantener el ordenamiento definido, sin afectar los filtros estándar de la sábana (ventas, fecha de lanzamiento, precio, etc.).
* Administración sencilla a través de carga y actualización de archivos **CSV**.
* Descarga de plantillas de ejemplo para agilizar el proceso.
* Edición de registros ya creados, sin necesidad de cargar todo nuevamente.

### Pantalla principal

Al ingresar a la app se encuentra una pantalla inicial con:

* **Videos explicativos**:
  * Cómo crear un CSV para el ordenamiento de la galería.
  * Cómo modificar un ordenamiento ya creado.

Estos recursos son útiles como guía rápida de uso.

<figure><img src="../../.gitbook/assets/image (172).png" alt=""><figcaption></figcaption></figure>

### 📂 Sección de Creación de CSV

1. Seleccionar el botón CREAR
2. Se abrirá una nueva pantalla con el título: **Ordenamiento de galería, asignación de scoring**
3. Descargar el **CSV de ejemplo** disponible en la app (sirve como plantilla).

{% hint style="success" %}
Al descargar el archivo aparecerá un pop up en el borde superior derecho confirmando la descarga existosa del mismo.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (171).png" alt=""><figcaption></figcaption></figure>

4. **Completar el archivo** con los productos que se desean ordenar.

Como plantilla de ejemplo verán algo así:

<figure><img src="../../.gitbook/assets/image (2).png" alt="" width="409"><figcaption></figcaption></figure>

**A tener en cuenta:**

* Los **ID de productos** utilizados en los ejemplos son ficticios y se muestran solo a modo ilustrativo. <mark style="background-color:$primary;">Los mismos deben cargarse entre comillas Ej: "4878"</mark>
* El **scoring** (puntaje) indicado en los ejemplos también es de referencia.
* Se recomienda **iniciar siempre el ordenamiento con el scoring “1”** e ir avanzando en forma ascendente (1, 2, 3, 4, …).
* En la sábana de productos, **los items con menor scoring se mostrarán primero**.
* El ordenamiento definido por la aplicación se mantiene **siempre que no se apliquen filtros del tipo `orderBy`** en la sábana (por ejemplo: ordenar por precio, fecha de lanzamiento o más vendidos).
* En caso de que el usuario seleccione uno de estos filtros `orderBy`, prevalecerá el criterio elegido por el cliente final en la navegación, por encima del orden definido en la App.

<figure><img src="../../.gitbook/assets/image (168).png" alt="" width="310"><figcaption></figcaption></figure>

* El ordenamiento definido por la App **sí se mantiene** al aplicar otros filtros presentes en la sábana (por ejemplo: talle, sub-categoría, etc.).

<figure><img src="../../.gitbook/assets/image (169).png" alt="" width="264"><figcaption></figcaption></figure>

5. En el **Paso 2** de la pantalla se debe colocar la ruta de la **categoría** donde se quiere aplicar el ordenamiento, o el nº de ID de la **colección.**

* Ejemplo nombre de categoría: `mujer/verano`
* Ejemplo ID de colección: `141`

<figure><img src="../../.gitbook/assets/image (173).png" alt=""><figcaption></figcaption></figure>

6. En el **Paso 3** se debe **subir el CSV** previamente armado con los productos que se quiere ordenar.

Ejemplo:

<figure><img src="../../.gitbook/assets/image (177).png" alt="" width="245"><figcaption></figcaption></figure>

Para ello se debe arrastrar el archivo y corroborar que luego figure como **"CSV cargado"** y con el nombre del archivo subido.

<figure><img src="../../.gitbook/assets/image (178).png" alt=""><figcaption></figcaption></figure>



7. En el **Paso 4** el sistema hace un **conteo automático de los productos** cargados y crea el registro. Para finalizar seleccionar el botón **"Crear ordenamiento"**

{% hint style="info" %}
Es importante verificar previamente los productos que figuran **a procesar** para asegurarse que se está tomando la cantidad total a ordenar en la sábana.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (9).png" alt="" width="264"><figcaption></figcaption></figure>

**⚡ Una vez guardado, el ordenamiento se aplica de manera automática en la sábana correspondiente.**

### 🔄 Sección de Modificación y/o búsqueda de CSV

Esta sección permite **gestionar y actualizar un ordenamiento ya creado**.

<figure><img src="../../.gitbook/assets/image (179).png" alt=""><figcaption></figcaption></figure>

A tener en cuenta:

* **Entidad:** no es posible modificar ese campo
* **Campos:** dejar vacío (no se debe completar)
* **Tamaño de la página:** cantidad de filas que mostrará al hacer la búsqueda
* **Filtro (Where): Se coloca el nº de ID de categoría o colección específica que se desee buscar.**

{% hint style="warning" %}
En caso de no estar buscando algo en particular. Simplemente seleccionado el botón **"Buscar"** sin completar ningún campo, se listarán a continuación todos los ordenamientos creados y configurados en algún momento.
{% endhint %}

Al realizar una búsqueda o aplicar un filtro, se listan las categorías o colecciones que ya cuentan con un ordenamiento configurado.\
La tabla de resultados muestra la siguiente información de relevancia:

* **Acciones** → Columna con accesos rápidos:
  * **View** → permite visualizar el detalle del registro.
  * **Edit** → abre el modal de edición, donde se pueden hacer modificaciones (cambiar categoría, descargar plantilla, subir nuevo archivo).
  * **Delete** → elimina el registro del _master data_.
* **Category** → Indica la categoría o colección sobre la que se aplica el ordenamiento.
* **CreatedIn** → Fecha en la que se creó el registro.
* **UpdatedIn** → Fecha en la que se realizó la última actualización.

<figure><img src="../../.gitbook/assets/image (184).png" alt=""><figcaption></figcaption></figure>

{% hint style="danger" %}
Si aparece con la leyenda **"null" en los último dos items mencionaos**, significa que ese ordenamiento no ha sido editado nunca luego de haberlo creado por primera vez. Los campos de Update indican si se ha actualizado o no ese ordenamiento.
{% endhint %}

**Al seleccionar EDIT** → abre un modal con más opciones:

* Cambiar el valor del campo **category:** de hacerlo el scoring definido para los productos aplicará en otra categoría (siempre y cuando los productos se encuentren ahi)

<figure><img src="../../.gitbook/assets/image (181).png" alt="" width="375"><figcaption></figcaption></figure>

* Descargar el registro actual en plantilla (útil si se necesita modificar un producto específico)

<figure><img src="../../.gitbook/assets/image (182).png" alt="" width="375"><figcaption></figcaption></figure>

{% hint style="success" %}
⚠️ **Recomendación:** siempre descargar la plantilla antes de realizar cambios para contar con un respaldo en caso de errores.
{% endhint %}

* **Seleccionar archivo:** para subir el nuevo ordenamiento con los cambios aplicados

<figure><img src="../../.gitbook/assets/image (183).png" alt="" width="375"><figcaption></figcaption></figure>

{% hint style="success" %}
Figurará en verde una leyenda con la cantidad de productos leídos, cuando el archivo adjunto se haya cargado correctamente --> **"CSV procesado correctamente: x productos"**&#x20;
{% endhint %}

* En caso de necesitar eliminar el archivo adjunto y cargar otro o corregir algo, está disponible el botón "LIMPIAR".

<figure><img src="../../.gitbook/assets/image (185).png" alt="" width="323"><figcaption></figcaption></figure>

{% hint style="warning" %}
Si se quiere cargar un nuevo ordenamiento en una ruta (categiría) o colección que ya tiene un ordenamiento aplicado, **NO crear uno nuevo dejando el inicial,** ya que generaría inconvenientes. Se debe llevar a cabo algunas de estas opciones:

* **Editar el ya existente**
* **Eliminarlo y crear uno nuevo de cero**
{% endhint %}

**⚡ Una vez guardado, el ordenamiento se aplica de manera automática en la sábana correspondiente.**
