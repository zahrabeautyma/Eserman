# 🦈 ESER-MAN Al Hoceïma
### *El Súper Héroe del Pescado Fresco*

> **Plataforma B2B de logística de pescado fresco** — Del puerto de Al Hoceïma a los restaurantes premium de Fez, Meknès, Oujda y Taza en menos de 24 horas.

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)]()
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)]()
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)]()
[![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-3.x-06B6D4?logo=tailwindcss&logoColor=white)]()

---

## ⵣ Identidad de Marca

**ESER-MAN** toma su nombre de la palabra rifeña **"Eserman"** (ⵉⵙⵔⵎⴰⵏ), que significa simplemente **pescado** en tamazight, la lengua amazigh del Rif. Un nombre que honra las raíces beréberes de Al Hoceïma y la tradición pesquera milenaria de esta región mediterránea del norte de Marruecos.

La identidad visual refleja este origen:
- 🔵 **Azul marino** (`#0066CC`) — el Mediterráneo profundo
- 🔵 **Cian turquesa** (`#00CED1`) — el agua clara de Al Hoceïma
- 🔴 **Rojo de la capa** (`#E63946`) — el acento heroico de la marca
- 🟡 **Dorado amazigh** (`#FFD700`) — símbolo de calidad premium
- El símbolo **ⵣ (Yaz)** aparece como marca de autenticidad bereber

---

## 🗂️ Estructura del Proyecto

```
eser-man/
├── index.html              # Página principal
├── README.md               # Este archivo
├── LICENSE                 # Licencia MIT
└── assets/
    ├── css/
    │   └── styles.css      # Estilos con variables CSS corporativas
    └── js/
        ├── cart.js         # Lógica del carrito B2B (cantidad en kg, envío)
        ├── payment.js      # Flujo de pago: modal de éxito + RIB + WhatsApp
        ├── chatbot.js      # Asistente virtual FAQ (sin IA externa)
        └── main.js         # Navbar, scroll, animaciones, utilidades
```

---

## ✨ Características Principales

### 🛒 Carrito B2B
- Selector de cantidad **por kilogramo (kg)** — incrementos de 0.5 kg
- **Lógica de envío automática:**
  - Pedido ≥ 500 DH → **Envío GRATIS** 🎉
  - Pedido < 500 DH → **+50 DH de envío**
- Barra de progreso visual hacia el umbral de envío gratis
- Persistencia en `localStorage` entre sesiones

### 💳 Flujo de Pago por Transferencia
1. Usuario pulsa **"Pago por Transferencia"**
2. El carrito se **oculta automáticamente**
3. Se abre el **Modal de Éxito** con:
   - Número de pedido único generado (ej. `ESM-20260319-8472`)
   - Resumen detallado con precios por kg
   - **Tarjeta RIB** copiable con datos bancarios de Attijariwafa Bank
   - Botón directo de **WhatsApp** con mensaje prellenado para enviar el comprobante
4. Al cerrar, el carrito se vacía (pedido confirmado)

### 🤖 Asistente Virtual
- 10 categorías de preguntas frecuentes (horarios, envío, certificados, pagos...)
- Reconocimiento por palabras clave (sin dependencia de APIs externas)
- Indicador de "está escribiendo..."
- Redirección a WhatsApp si no hay respuesta adecuada

### 🔍 SEO Optimizado
- Meta tags completos para búsquedas de `pescado fresco Al Hoceïma`, `proveedor pescado Fes`, `proveedor pescado Meknes`
- Datos estructurados **Schema.org** (`FoodEstablishment`)
- **Open Graph** para WhatsApp/Facebook
- **Twitter Card** grande
- Meta geolocalización (región MA-05)

### 🎨 Diseño
- Variables CSS corporativas para colores (fácil personalización)
- Patrón amazigh decorativo en fondos
- Animaciones CSS (float, slideIn, confetti en modal de éxito)
- Totalmente **responsive** (mobile-first)
- Accesibilidad: roles ARIA, labels, focus visible

---

## 🚀 Instalación y Uso

### Opción 1 — Abrir directamente
```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/eser-man.git
cd eser-man

# Abrir en el navegador
open index.html
# o en Windows:
start index.html
```

### Opción 2 — Servidor local (recomendado)
```bash
# Con Python
python -m http.server 8000
# Luego abre: http://localhost:8000

# Con Node.js (npx)
npx serve .
```

### Opción 3 — GitHub Pages
1. Sube el repositorio a GitHub
2. Ve a **Settings → Pages**
3. Selecciona `main` branch y carpeta `/ (root)`
4. ¡Tu web estará en `https://tu-usuario.github.io/eser-man/`!

---

## ⚙️ Personalización Rápida

### Cambiar colores corporativos
Edita las variables en `assets/css/styles.css`:
```css
:root {
  --color-ocean:     #0066CC;  /* Azul marino */
  --color-turquoise: #00CED1;  /* Cian */
  --color-cape:      #E63946;  /* Rojo de la capa */
  --color-gold:      #FFD700;  /* Dorado amazigh */
}
```

### Cambiar número de WhatsApp
Busca en `assets/js/cart.js`:
```javascript
const WHATSAPP_NUMBER = '212600000000'; // Sin el +
```

### Cambiar datos bancarios (RIB)
Edita en `assets/js/payment.js`:
```javascript
const BANK_DETAILS = {
  bank:   'Attijariwafa Bank',
  holder: 'ESER-MAN SARL',
  rib:    '007 810 000 123 456 7890 12',
  ribRaw: '007810000123456789012',
};
```

### Cambiar umbral de envío gratis
En `assets/js/cart.js`:
```javascript
const SHIPPING_FREE_THRESHOLD = 500; // DH
const SHIPPING_COST           = 50;  // DH
```

### Añadir o modificar productos
En `assets/js/cart.js`, edita el array `products`:
```javascript
const products = [
  {
    id:    1,
    name:  'Pulpo Fresco',
    price: 85,        // DH por kg
    unit:  'kg',
    // ...
  },
  // Añade más productos aquí
];
```

---

## 🛠️ Tecnologías Usadas

| Tecnología | Versión | Uso |
|---|---|---|
| HTML5 | — | Estructura semántica + accesibilidad ARIA |
| CSS3 | — | Variables corporativas, animaciones, responsive |
| JavaScript | ES6+ | Carrito, pagos, chatbot, interactividad |
| [Tailwind CSS](https://tailwindcss.com) | 3.x (CDN) | Utilidades de maquetación |
| [Lucide Icons](https://lucide.dev) | latest (CDN) | Iconografía vectorial |
| [Google Fonts](https://fonts.google.com) | — | Inter + Poppins |
| LocalStorage | — | Persistencia del carrito entre sesiones |

> **Sin frameworks JS pesados** — código vanilla, carga rápida, sin build step.

---

## 📋 Pendiente / Roadmap

- [ ] Formulario de contacto con backend (Node.js / PHP)
- [ ] Panel de administración para gestionar pedidos
- [ ] Integración con pasarela de pago marroquí (CMI, PayZone)
- [ ] Versión en árabe (العربية) y amazigh (ⵜⴰⵎⴰⵣⵉⵖⵜ)
- [ ] PWA con Service Worker para uso offline
- [ ] Mapa de cobertura interactivo
- [ ] Sistema de seguimiento de pedidos en tiempo real

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:
1. Haz un fork del repositorio
2. Crea una rama (`git checkout -b feature/mi-mejora`)
3. Haz commit de tus cambios (`git commit -m 'Añadir: descripción'`)
4. Push a la rama (`git push origin feature/mi-mejora`)
5. Abre un Pull Request

---

## 📄 Licencia

MIT © 2026 ESER-MAN Al Hoceïma

---

<div align="center">

**Hecho con ❤️ en Al Hoceïma, Marruecos**

ⵣ *Amazigh Forever* ⵣ

[🐟 Ver demo](https://tu-usuario.github.io/eser-man/) · [📱 WhatsApp](https://wa.me/212600000000) · [📧 Email](mailto:contact@eserman.ma)

</div>
