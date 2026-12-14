# Examen Final — Sitio Web: Construcciones Maibru

* **Estudiante:** Maite Ramirez
* **Proyecto:** Construcciones Maibru
* **Fecha:** 
* **Sitio en Local:** `http://respaldo.local` (LocalWP)
* **Sitio en Producción:** [https://maitevrm.infinityfree.me/](https://maitevrm.infinityfree.me/)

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

### Cómo se ve en Local (`Local.png`)
![Entorno Local Construcciones Maibru](Local.png)

### Cómo se ve en Producción (`Producción.png`)
![Entorno Producción Construcciones Maibru](Producción.png)

---

## 3. Comparativa: Prototipo en Stitch vs. Mi sitio en WordPress

Para armar el diseño me guié por el prototipo que hice antes en **Google Stitch**. Seguí exactamente su misma estructura y orden de las secciones dentro de WordPress, pero decidí cambiar los colores y la tipografía para adaptarlos mejor a la identidad de **Construcciones Maibru** y al rubro de instalación de ventanas, logrando que se lea más claro y se vea bien tanto en celular como en computador.

![Comparativa Stitch vs WordPress](Comparativa-stitch.png)

---

## 4. Prueba de Rendimiento (Google Lighthouse / PageSpeed Insights)

Hice la medición en **modo Móvil** sobre mi enlace en producción (`https://maitevrm.infinityfree.me/`) el **14 de diciembre de 2026**.

### Captura del resultado final (`lighthouse-final.png`)
![Reporte Lighthouse Final Móvil](lighthouse-final.png)

---

## 5. Reflexión Final

Hacer y subir el sitio web de **Construcciones Maibru** me sirvió mucho para entender cómo funciona trabajar entre el sitio local y el sitio en vivo.

En esta entrega tuve un problema con mi página donde no podía ver las actualizaciones que iba haciendo, así que al principio tuve que agregar /nocache en el enlace para poder revisar los cambios. Al final lo solucioné con la ayuda de la profesora, donde tuve que eliminar mi primer sitio y crear otro nuevo. Como yo había guardado un respaldo en local (`http://respaldo.local`), lo exporté y lo importé en **InfinityFree** (https://maitevrm.infinityfree.me/). Así tuve que seguir trabajando: editaba todo en el respaldo local, lo exportaba y después lo importaba en producción.

También me sirvió mucho comparar mi diseño con el prototipo de **Google Stitch**, ya que seguí su misma estructura pero cambié los colores y la tipografía para adaptarlos a mi proyecto de instalación de ventanas. Por último, al revisar el rendimiento en PageSpeed Insights vi que la imagen principal era muy pesada, así que comprimi todas las imagenes y active los plugins de caché logré que el sitio cargara rápido y subiera a **99/100** en móvil.

---



