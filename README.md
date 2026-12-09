# Valhalla — Landing Page

Landing page oficial para **Valhalla**, startup de Medellín dedicada a auditar la calidad y seguridad del software de pymes latinoamericanas (proyecto de enseñanza).

🌐 **Ver sitio desplegado en vivo:** https://esteban007-sys.github.io/Entregable_prueba/

---

## 👨‍💻 Autor

* **Esteban Zapata** — Desarrollador Frontend

---

## 🛠️ Tecnologías y Arquitectura

Este proyecto fue construido aplicando un enfoque **mobile-first** (adaptable desde `320px` hasta pantallas de escritorio de `1440px` o más) y cumpliendo con los estándares de **HTML5 semántico** y accesibilidad:

* **HTML5 Semántico:** Uso estricto de etiquetas estructurales para garantizar accesibilidad y navegación por teclado.
* **100 % Tailwind CSS:** Maquetación completa utilizando clases de utilidad de Tailwind CSS v4 (Browser CDN) conectadas a un sistema de diseño centralizado mediante variables CSS (`:root` en `css/Estilos.css` y `@theme inline`).
  * **Menú móvil desplegable:** Implementado mediante el patrón *Checkbox Hack* (`<input type="checkbox">` + `peer-checked`).
  * **Acordeón de Preguntas Frecuentes (FAQ):** Resuelto con las etiquetas nativas `<details>` y `<summary>`.
  * **Carrusel de Testimonios:** Implementado con enlaces internos (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`), `CSS Scroll Snap` y la pseudoclase `:target` para resaltar la tarjeta activa.


## 🚀 Despliegue

El sitio se encuentra publicado a través de **GitHub Pages** directamente desde la rama `main` tras integrar las funcionalidades mediante ramas de características (*feature branches*), commits convencionales y Pull Requests.
