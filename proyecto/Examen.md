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

## 5. Reflexión Final

Crear y publicar el sitio web de **Construcciones Maibru** fue una experiencia muy práctica para entender cómo funciona realmente pasar un proyecto de WordPress a producción.

Uno de los momentos más desafiantes fue cuando empecé a notar que los cambios que hacía no se veían actualizados en el sitio en vivo. Al principio tuve que usar el parámetro `?nocache` en la URL para poder revisar las modificaciones, pero finalmente, con la ayuda de la profesora, vimos que lo mejor era eliminar esa primera instalación y crear un sitio nuevo desde cero. 

Para no perder mi avance, guardé un respaldo completo en local (**LocalWP**, `http://respaldo.local`) y lo importé en **InfinityFree** (`https://maitevrm.infinityfree.me/`). A partir de ahí, adopté esa rutina de trabajo: editaba y probaba todo con calma en mi respaldo local, y luego lo exportaba e importaba en producción. Esto me enseñó lo importante que es tener siempre una copia de seguridad a mano antes de hacer cambios grandes.

En cuanto al diseño, mantuve la estructura base del prototipo que armé en **Google Stitch**, pero decidí cambiar los colores y la tipografía para darle una identidad más propia al rubro de instalación de ventanas y que se leyera mejor. Por último, revisar el rendimiento en PageSpeed Insights me ayudó a darme cuenta de cuánto pesaba la imagen principal; al pasarla a formato **WebP** y configurar los plugins de caché (**WP Super Cache** y **Autoptimize**), logré subir el puntaje móvil hasta **99/100**, dejando la página rápida y lista para usarse.
Finalmente, en la etapa de optimización y diseño, se conservó la estructura base del prototipo creado en **Google Stitch** adaptando colores y tipografía a la identidad del rubro de instalación de ventanas, y se aplicaron mejoras de rendimiento —conversión de la imagen principal a **WebP**, activación de **WP Super Cache** y optimización con **Autoptimize**— que permitieron alcanzar un puntaje de **99/100 en rendimiento móvil** en Google PageSpeed Insights.


