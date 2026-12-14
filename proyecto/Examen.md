# Examen Final — Sitio Web Corporativo: Construcciones Maibru

* **Estudiante:** Maite Ramirez 
* **Proyecto:** Construcciones Maibru
* **Fecha de entrega:** 
* **Entorno Local:** `http://respaldo.local` (LocalWP)
* **Entorno de Producción:** https://maitevrm.infinityfree.me/

---

## 1. Descripción del Proyecto y Estructura del Sitio

**Construcciones Maibru** es un sitio web corporativo desarrollado en WordPress especializado en la instalación de ventanas, remodelaciones y terminaciones en obras residenciales y comerciales, facilitando la solicitud de presupuestos y la muestra de trabajos realizados.

### Arquitectura de Páginas e Implementación
* **Inicio:** Portada principal con propuesta de valor, acceso rápido a servicios destacados y llamado a la acción para cotizaciones.
* **Servicios:** Detalle de especialidades centrado en **instalación y recambio de ventanas** (aluminio, PVC y termopanel), además de remodelaciones, ampliaciones y terminaciones.
* **Proyectos / Portafolio:** Muestra visual de instalaciones y obras ejecutadas con enfoque en acabado y aislación.
* **Blog:** Artículos informativos, consejos de mantenimiento y novedades sobre eficiencia térmica y construcción.
* **Contacto:** Formulario funcional de cotización y consultas implementado con **Forminator**, junto a datos directos de atención.
* **Páginas Legales:** Política de Privacidad y Política de Cookies adaptadas al sitio.

---

## 2. Evidencia de Desarrollo Local vs. Producción

El sitio fue diseñado y estructurado inicialmente en un entorno local utilizando **LocalWP** (`http://respaldo.local`) y posteriormente migrado e implementado en servidor en vivo sobre **InfinityFree** (`https://maitevrm.infinityfree.me/`).

### Vista en Entorno Local (`Local.png`)
![Entorno Local Construcciones Maibru](Local.png)

### Vista en Entorno de Producción (`Producción.png`)
![Entorno Producción Construcciones Maibru](Producción.png)

---

## 3. Comparativa de Diseño: Prototipo Stitch vs. Implementación WordPress

Se tomó como referencia el prototipo diseñado en **Google Stitch** para conservar la **estructura general, la jerarquía de contenidos y la distribución de los bloques** dentro del editor de WordPress, asegurando una navegación clara y responsiva tanto en móviles como en escritorio.

Durante la implementación se decidió **no replicar exactamente la paleta cromática ni la tipografía original del prototipo**, adaptándolas a una combinación visual propia de **Construcciones Maibru** que mejora el contraste, la legibilidad en pantalla y la coherencia con la identidad visual del rubro de instalación de ventanas y construcción.

![Comparativa Stitch vs WordPress](Comparativa-stitch.png)

---

## 4. Auditoría de Rendimiento y Calidad (Google Lighthouse / PageSpeed Insights)

Se realizó la auditoría técnica en **vista Móvil** sobre la URL de producción (`https://maitevrm.infinityfree.me/`) el **14 de diciembre de 2026**.

### Captura Oficial del Reporte (`lighthouse-final.png`)
![Reporte Lighthouse Final Móvil](lighthouse-final.png)

---

---

---

---

## 5. Reflexión Final

Hacer y subir el sitio web de **Construcciones Maibru** me sirvió mucho para entender cómo funciona trabajar entre el sitio local y el sitio en vivo.

En esta entrega tuve un problema con mi página donde no podía ver las actualizaciones que iba haciendo, así que al principio tuve que agregar `?nocache` en el enlace para poder revisar los cambios. Al final lo solucioné con la ayuda de la profesora, donde tuve que eliminar mi primer sitio y crear otro nuevo. Como yo había guardado un respaldo en local (`http://respaldo.local`), lo exporté y lo importé en **InfinityFree** (`https://maitevrm.infinityfree.me/`). Así tuve que seguir trabajando: editaba todo en el respaldo local, lo exportaba y después lo importaba en producción.

También me sirvió mucho comparar mi diseño con el prototipo de **Google Stitch**, ya que seguí su misma estructura pero cambié los colores y la tipografía para adaptarlos a mi proyecto de instalación de ventanas. Por último, al revisar el rendimiento en PageSpeed Insights vi que la imagen principal era muy pesada, así que al pasarla a formato **WebP** y activar los plugins de caché logré que el sitio cargara rápido y subiera a **99/100** en móvil.

