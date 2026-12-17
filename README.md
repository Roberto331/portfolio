# Portfolio · Roberto González

Portfolio personal de **Roberto González**, Técnico de Sistemas y Desarrollador en Ourense.

**🔗 Web:** https://roberto331.github.io/portfolio/
**💼 LinkedIn:** https://www.linkedin.com/in/roberto-gonz%C3%A1lez-b0801a178/

![Vista previa del portfolio](og.png)

## Qué es

Es una web de una sola página con estética de terminal y editor de código, pensada para presentar mi perfil de **soporte IT, sistemas y desarrollo**:

- **Intro tipo terminal:** se elige el idioma, se escribe y se ejecuta un pequeño programa en Java y una lluvia de binario da paso a la bienvenida. Se puede saltar y no se repite en las siguientes visitas.
- **Rueda de navegación:** tarjetas en arco que se arrastran, giran solas y abren cada sección sin hacer scroll.
- **Sobre mí como código:** un `sobre-mi.java` que se escribe solo, con resaltado de sintaxis, y un botón **Ejecutar** que lo convierte en texto legible.
- **Tarjeta identificativa con física:** cuelga de su cinta y se puede arrastrar.
- **Proyectos como minijuego de plataformas 2D:** caminas por el nivel y entras por la puerta de cada proyecto para abrir su demo interactiva (con datos ficticios). También se pueden ver como lista.
- **Formación y tecnologías** en pestañas, más un formulario de contacto.
- **Tres idiomas** (español, inglés y gallego) y traducción automática al resto.
- **Diseño adaptado** a móvil, tablet y escritorio, y respeto a `prefers-reduced-motion`.

## Tecnología

- **HTML, CSS y JavaScript sin frameworks ni dependencias:** todo está en un único `index.html`.
- **Canvas 2D** para los efectos y el juego: la lluvia de binario, los destellos de la rueda, el minijuego de proyectos y la animación de escritura.
- **CSS moderno:** container queries, `clamp()`, máscaras y animaciones.
- **i18n propio** con atributos `data-i`.
- **Alojada en GitHub Pages.**

## Estructura

```
index.html    → toda la web (estructura, estilos y lógica)
foto.jpg      → foto de la tarjeta identificativa
og.png        → imagen de vista previa al compartir (LinkedIn, etc.)
favicon.svg   → icono de la pestaña
```

## Ejecutarlo en local

No necesita instalar nada:

```bash
git clone https://github.com/Roberto331/portfolio.git
cd portfolio
python3 -m http.server 8000   # y abre http://localhost:8000
```

## Contacto

📧 roberto.gonzalez.fernandes@gmail.com · [LinkedIn](https://www.linkedin.com/in/roberto-gonz%C3%A1lez-b0801a178/) · [GitHub](https://github.com/Roberto331)
