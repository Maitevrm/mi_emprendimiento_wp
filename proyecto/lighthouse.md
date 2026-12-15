# Informe de Lighthouse — Construcciones Maibru

* **Sitio analizado:** https://maitevrm.infinityfree.me/
* **Herramienta:** Google PageSpeed Insights / Lighthouse (medición final: 15 de diciembre de 2026)
* **Enlace del informe (móvil):** https://pagespeed.web.dev/analysis/https-maitevrm-infinityfree-me/aj9vizinz8i5u76z3ybrau?form_factor=mobile
* **Enlace del informe (ordenador):** https://pagespeed.web.dev/analysis/https-maitevrm-infinityfree-me/aj9vizinz8i5u76z3ybrau?form_factor=desktop

## 1. Comparativa de puntajes (Antes vs. Después)

Se realizó una medición inicial en móvil y ordenador y luego se aplicaron optimizaciones reales sobre el sitio en producción para acelerar la carga en ambos dispositivos:

| Categoría | Antes (Móvil) | Después (Móvil) | Antes (Ordenador) | Después (Ordenador) |
| :--- | :---: | :---: | :---: | :---: |
| **Rendimiento (Performance)** | 96 / 100 | **99 / 100** | 87 / 100 | **99 / 100** |
| **Accesibilidad (Accessibility)** | 100 / 100 | **100 / 100** | 96 / 100 | **100 / 100** |
| **Prácticas recomendadas (Best Practices)** | 100 / 100 | **100 / 100** | 100 / 100 | **100 / 100** |
| **SEO** | 92 / 100 | **92 / 100** | 92 / 100 | **92 / 100** |

## 2. Mejoras aplicadas en producción

1. **Optimización de imágenes a WebP:** Se convirtieron las imagens a formato **WebP** ligero y se verificó el texto alternativo (`alt`) de las imágenes, logrando que el rendimiento en ordenador subiera de 87 a 99 puntos y en móvil de 96 a 99.
2. **Activación de caché con WP Super Cache:** Se instaló y configuró el plugin **WP Super Cache** en para servir copias estáticas rápidas y reducir el tiempo de respuesta del servidor en InfinityFree.

## 3. Evidencia del resultado final (15 de diciembre de 2026)

### Resultado en Móvil
![Reporte Lighthouse Final en Móvil](img/Lighthouse-movil.png)

### Resultado en Ordenador
![Reporte Lighthouse Final en Ordenador](img/Lighthouse-ordenador.png)
