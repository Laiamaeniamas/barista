# ☕ Barista Atelier Studio — Calculadora Barista

Calculadora web interactiva, rápida y sin dependencias para escalar **44 recetas de café de especialidad** a la capacidad exacta de cualquier vaso (`ml` u `oz`), optimizada tanto para **Moka Italiana (Bialetti 1–12 tazas)** como para **Máquina Espresso (estándar SCA)** y **métodos filtrados**.

---

## ✨ Características principales

- **Calibración dual Moka Italiana & Espresso SCA:**
  - Soporte para cafeteras Moka de **1, 2, 3, 4, 6, 9 y 12 tazas** (o modo **Auto**) con extracción **Concentrada (~48% corte temprano)** y **Clásica (~70%)**.
  - Modo **Máquina Espresso** proporcional o fijo por shots dobles, con ratio (`1:1.5`, `1:2`, etc.) y yield configurables.
- **44 recetas auditadas en 6 categorías:**
  - **Clásicos calientes:** Latte, Flat White, Cappuccino, Cortado, Café con Leche, Latte Macchiato, Espresso / Moka Solo, Café Romano, Magic, Piccolo, Macchiato, Long Black y Americano.
  - **Sabores & Postres:** Cappuccino Saborizado, Spanish Latte, Café Bombón, Mocha, Mocha Blanco, Caramel Latte, Vanilla Latte, Miel & Canela, Mocha Canela, Affogato y Dirty Chai.
  - **Frías:** Iced Latte, Iced Spanish, Caffè Shakerato, Iced Americano, Espresso/Moka Tonic, Iced Mocha, Cold Brew Frío y Frappé.
  - **Matcha & Sin Café:** Matcha Latte, Iced Matcha, Chai Latte y Chocolate Caliente.
  - **Moka & Filtrados:** Moka Hoffmann, V60 Hoffmann, V60 4:6 Kasuya, Japanese Iced V60, Prensa Francesa Hoffmann, AeroPress Hoffmann, Chemex SCA y Cold Brew Concentrado.
  - **Propia (Mezclador libre):** arma tus propios porcentajes y guarda recetas en el navegador (`localStorage`).
- **Diagrama óptico interactivo (SVG):** muestra capas en tiempo real, menisco, cubos de hielo, regla graduada (`ml` / `oz`), espacio libre (*headspace*) y diagrama de Bialetti.
- **Cálculos físicos reales:** densidades reales (`1.03 g/ml` leche, `1.30 g/ml` condensada, `1.42 g/ml` miel, `1.28 g/ml` salsas, `0.70 g/ml` gelato, `0.92 g/ml` hielo), leche fría exacta en jarra según expansión de espuma, retención de agua `~2 ml/g` en filtrados y estimación de cafeína por vaso.
- **Cronómetro guiado paso a paso:** resalta cada fase en vivo con alertas de tiempo y se reinicia automáticamente al cambiar de bebida.
- **Diseño móvil y offline:** un único `index.html` sin build ni frameworks, con temas **Roastery Noir** (oscuro) y **Crema** (claro), carrusel táctil, botones ampliados (`@media (pointer: coarse)`), impresión limpia y manifiesto web (`manifest.webmanifest`) para añadir a pantalla de inicio.

---

## 🚀 Uso rápido

### En local (sin servidor)
Abre directamente `index.html` en cualquier navegador moderno (Chrome, Edge, Safari o Firefox).

### Publicar gratis en línea (GitHub Pages / Vercel / Cloudflare Pages / Netlify)
Al ser un sitio estático puro (sin paso de compilación):

- **GitHub Pages:** sube estos archivos a un repositorio → *Settings → Pages → Deploy from a branch* (`main` / `/ (root)`).
- **Vercel / Cloudflare Pages / Netlify:** importa el repositorio sin comando de build y con directorio de salida `.`.

Una vez publicado en HTTPS, puedes abrir el enlace desde tu celular y tocar **«Añadir a pantalla de inicio»** para usarlo como app independiente.

---

## 📂 Estructura del proyecto

```text
calculadora-barista/
├── index.html            # Aplicación completa (HTML + CSS + JS)
├── manifest.webmanifest  # Manifiesto PWA para instalación móvil
├── icon.svg              # Ícono vectorial de la aplicación
├── README.md             # Documentación del proyecto
├── LICENSE               # Licencia MIT
└── .gitignore            # Exclusiones para Git
```

---

## 📄 Licencia

Distribuido bajo la licencia [MIT](LICENSE).
