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

El sitio fue diseñado y estructurado inicialmente en un entorno local utilizando **LocalWP** (`http://respaldo.local`) y posteriormente migrado e implementado en servidor en vivo sobre **InfinityFree** con certificado SSL activo (`https://maitevrm.infinityfree.me/`).

### Vista en Entorno Local (`Local.png`)
![Entorno Local Construcciones Maibru](Local.png)

### Vista en Entorno de Producción (`Producción.png`)
![Entorno Producción Construcciones Maibru](Producción.png)

---

## 3. Comparativa de Diseño: Prototipo Stitch vs. Implementación WordPress

Se tomó como base el prototipo visual diseñado en **Google Stitch** para trasladar la jerarquía visual, paleta cromática, tipografía y distribución de bloques al editor de bloques de WordPress (Gutenberg), manteniendo coherencia estética y responsividad en dispositivos móviles y escritorio.

![Comparativa Stitch vs WordPress](Comparativa-stitch.png)

---

## 4. Auditoría de Rendimiento y Calidad (Google Lighthouse / PageSpeed Insights)

Se realizó la auditoría técnica en **vista Móvil** sobre la URL de producción (`https://maitevrm.infinityfree.me/`) el **14 de diciembre de 2026**, obteniendo las cuatro métricas principales en rango óptimo (verde):

| Métrica Lighthouse (Móvil) | Puntaje Obtenido | Estado |
| :--- | :---: | :---: |
| **Rendimiento (Performance)** | **99 / 100** | Óptimo (Verde) |
| **Accesibilidad (Accessibility)** | **100 / 100** | Óptimo (Verde) |
| **Prácticas Recomendadas (Best Practices)** | **100 / 100** | Óptimo (Verde) |
| **SEO** | **92 / 100** | Óptimo (Verde) |

### Optimizaciones Técnicas Aplicadas
1. **Optimización de Recursos Críticos (LCP):** Conversión y compresión de la imagen principal de portada a formato **WebP** de bajo peso (< 150 KB), reduciendo drásticamente el tiempo de carga inicial en redes móviles.
2. **Caché de Página Estática:** Implementación y configuración de **WP Super Cache** para servir versiones HTML estáticas y compensar la latencia del servidor gratuito.
3. **Minificación y Optimización de Entrega:** Compresión de archivos HTML, CSS y JavaScript mediante **Autoptimize** para evitar bloqueos de renderizado.
4. **Corrección de Rutas y Contenido Mixto:** Verificación de enlaces internos y medios bajo protocolo seguro `HTTPS`.

### Captura Oficial del Reporte (`lighthouse-final.png`)
![Reporte Lighthouse Final Móvil](lighthouse-final.png)

---

## 5. Documentación Complementaria del Repositorio

* [Registro de Decisiones Técnicas (`Decisiones.md`)](Decisiones.md)
* [Plan de Continuidad y Mantenimiento (`plan-de-continuidad.md`)](plan-de-continuidad.md)
* [Auditoría Inicial Lighthouse (`lighthouse.md`)](lighthouse.md)
* [Historial de Prompts Utilizados (`prompts/`)](prompts/)
