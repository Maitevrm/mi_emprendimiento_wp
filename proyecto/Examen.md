# Examen Final — Sitio Web: Construcciones Maibru

* **Estudiante:** Maite Ramirez
* **Proyecto:** Construcciones Maibru
* **Fecha:** 16/12/2026
* **Sitio en Local:** `http://respaldo.local` (LocalWP)
* **Sitio en Producción:** [https://maitevrm.infinityfree.me/](https://maitevrm.infinityfree.me/)
* **Respaldo del sitio:** https://drive.google.com/drive/folders/1IOJNzHCI_5KxNn4tkcYF1FdBZD8OVTA2?usp=sharing

---

## 1. De qué trata mi proyecto y cómo está armado

**Construcciones Maibru** es un sitio web hecho en WordPress enfocado principalmente en la **instalación y recambio de ventanas** (aluminio, PVC y termopanel), además de remodelaciones y terminaciones en general. La idea del sitio es mostrar los trabajos realizados y facilitar que los clientes puedan pedir presupuestos o contactarse directo.

### Páginas que creé en el sitio

* **Inicio:** Portada principal donde se presenta el servicio, lo que hacemos y botones para pedir cotización.
* **Servicios:** Explicación de los trabajos que ofrecemos, centrado en la **instalación de ventanas**, remodelaciones, ampliaciones y terminaciones.
* **Proyectos / Portafolio:** Galería con fotos de trabajos e instalaciones hechas.
* **Blog:** Sección con artículos y consejos sobre ventanas, mantenimiento y construcción.
* **Contacto:** Formulario funcional hecho con **Forminator** para recibir cotizaciones y consultas, junto con los datos de contacto.
* **Páginas Legales:** Política de Privacidad y Política de Cookies adaptadas para el sitio.

---

## 2. Sitio Local vs. Sitio en Producción

Primero armé todo el diseño y el contenido en mi computador usando **LocalWP** (`http://respaldo.local`) y después lo subí a internet usando **InfinityFree** (`https://maitevrm.infinityfree.me/`).

### Cómo se ve en Local 
![Entorno Local Construcciones Maibru](img/Local.png)

### Cómo se ve en Producción 
![Entorno Producción Construcciones Maibru](img/Produccion.png)

---

## 3. Comparativa: Prototipo en Stitch vs. Mi sitio en WordPress

Para armar el diseño me guié por el prototipo que hice antes en **Google Stitch**. Seguí exactamente su misma estructura y orden de las secciones dentro de WordPress, pero decidí cambiar los colores y la tipografía para adaptarlos mejor a la identidad de **Construcciones Maibru** y al rubro de instalación de ventanas, logrando que se lea más claro y se vea bien tanto en celular como en computador.

![Comparativa Stitch vs WordPress](img/Comparativa-stitch.png)

---

## 4. Prueba de Rendimiento (Google Lighthouse / PageSpeed Insights)

Hice la medición en **modo Móvil** sobre mi enlace en producción (`https://maitevrm.infinityfree.me/`) el **15 de diciembre de 2026**.

### Captura del resultado final 
![Reporte Lighthouse Final Móvil](img/Lighthouse-movil.png)

---

---

## 5. Reflexión Final

Lo que más me costó durante esta entrega fue lograr que el sitio en producción mostrara las actualizaciones que iba haciendo, ya que el servidor guardaba la versión antigua y tenía que estar agregando /nocache en el enlace para poder revisar los cambios. Al final lo resolví con la ayuda de la profesora: tuve que eliminar mi primer sitio en InfinityFree y crear uno nuevo desde cero. Como ya había guardado un respaldo completo en local (`http://respaldo.local`), lo exporté y lo importé en el sitio nuevo, y desde ese momento seguí trabajando editando todo en local para luego exportarlo e importarlo en producción.

En cambio, lo que más me gustó construir fue la página de inicio y el diseño general de **Construcciones Maibru**, tomando la estructura del prototipo que armé en **Google Stitch** pero cambiando los colores y la tipografía para darle identidad propia al rubro de instalación de ventanas y terminaciones, además de dejar funcionando el formulario de contacto para que los clientes puedan pedir presupuestos de verdad.

En este proceso, la IA me ayudó bastante para ordenar ideas, redactar textos de las secciones, estructurar la documentación en Markdown y guiarme para pasar las imagenes a **WebP** y configurar **WP Super Cache** para mejorar el puntaje de Lighthouse hasta **99/100** en móvil. Sin embargo, también me estorbó cuando me daba respuestas demasiado largas o técnicas que no coincidían bien con las opciones gratuitas de InfinityFree o con la forma en que estaba manejando mi respaldo. Por eso siento que entiendo bien cómo armar las páginas y bloques en WordPress con el tema **Twenty Twenty-Five**, cómo configurar formularios en **Forminator**, cómo respaldar en **LocalWP**, migrar con **All-in-One WP Migration** y subir todo a GitHub, mientras que la parte donde me apoyé más en la IA sin dominarla por completo fue en los ajustes técnicos de caché de **WP Super Cache**.

Si empezara este proyecto hoy desde cero, tendría mucho más orden desde el principio con los respaldos y los nombres de los archivos antes de subir nada, optimizaría todas las imágenes a **WebP** antes de cargarlas en WordPress e iría escribiendo mensajes claros en cada commit de GitHub desde el primer día. De todas formas, sí me gustaría continuar con este sitio porque corresponde a un proyecto real (**Construcciones Maibru SpA**), y en una etapa 2 me gustaría contratar un dominio propio (`.cl`), sumar más fotos reales de obras terminadas, agregar una sección o formulario más detallado para cotizar ventanas según medidas y tipo de vidrio (PVC, aluminio o termopanel) y conectar el contacto directo con WhatsApp Business para responder más rápido a los clientes.
