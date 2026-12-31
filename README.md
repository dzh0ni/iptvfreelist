# 📺 IPTV Free List · Player

[![Demo](https://img.shields.io/badge/Demo-en%20vivo-7cff4d?style=for-the-badge)](https://dzh0ni.github.io/iptvfreelist/)
[![Licencia](https://img.shields.io/badge/Licencia-MIT-blue?style=for-the-badge)](LICENSE)

Reproductor IPTV sin servidor, sin proxy y sin instalación. Todo vive en un único archivo index.html que se abre directamente en el navegador.

<p align="center">
  <img src="https://raw.githubusercontent.com/dzh0ni/iPTV-FREE-LIST/master/logo.png"
       alt="IPTV Free List" width="260" referrerpolicy="no-referrer">
</p>

---

## 🚀 Uso

1. Clona o descarga el repositorio.
2. Abre el archivo index.html en tu navegador.
3. No requiere servidor ni instalación.

git clone https://github.com/dzh0ni/iptvfreelist.git
cd iptvfreelist
# Abre index.html en tu navegador

---

## 🧭 Estructura del proyecto

iptvfreelist/
├── index.html      # Aplicación completa (HTML + CSS + JS)
├── LICENSE
└── README.md

Todo el código vive en un único archivo para facilitar su despliegue en cualquier hosting estático (Netlify, Vercel, GitHub Pages, servidor propio, etc.).

---

## ✨ Características

- 🎬 Reproductor HLS con hls.js + respaldo nativo (Safari / iOS).
- 📂 Listas M3U propias: pega, carga desde URL o arrastra un archivo.
- ☁️ Lista BASE pública (iptvfreelist.m3u) en modo solo lectura.
- 🗂️ Categorías por group-title con filtro y buscador.
- 🎲 Aleatorio puntual y aleatorio al terminar cada canal.
- 💾 Persistencia en localStorage (lista, volumen, posición, categoría).
- 📺 Modo TV automático al girar el móvil en apaisado.
- 🖥️ Pantalla completa con bloqueo de orientación en táctil.
- 🔤 Font Awesome para iconos (sin emojis).
- 🖼️ Motor de logos con proxy → original → placeholder.

---

## ⌨️ Atajos de teclado

| Tecla | Acción |
|-------|--------|
| Espacio | Reproducir / pausar |
| ← / → | Retroceder / avanzar 10 s |
| ↑ / ↓ | Subir / bajar volumen |
| N | Canal siguiente |
| P | Canal anterior |
| R | Canal aleatorio |
| M | Silenciar |
| L | Mostrar / ocultar lista |
| F | Pantalla completa |

---

## 🛰️ Lista BASE

La lista pública se lee desde:

https://raw.githubusercontent.com/dzh0ni/iPTV-FREE-LIST/master/iptvfreelist.m3u

Mayús + clic en el botón BASE permite indicar otra ruta o URL.

---

## 🧩 Tecnologías

- HTML5 + CSS3 (variables, grid, dialog, backdrop-filter)
- JavaScript vanilla (sin frameworks)
- hls.js
- Font Awesome 6
- images.weserv.nl (proxy de imágenes)

---

## 📄 Licencia

Este repositorio (el código, la estructura y los textos) se publica bajo la licencia incluida en el archivo `LICENSE`.

Las listas y enlaces de terceros pertenecen a sus respectivos autores y se rigen por las licencias de sus proyectos originales, no por la de este repositorio.

---

## 📧 Contacto

- 👥 **dZh0ni:** [Telegram](https://t.me/dZh0ni_Dev) — Mantenedor del repositorio

<p align="right">
  <img src="https://img.shields.io/badge/Developer%20by-dZh0ni-blue?style=flat-square" alt="NG">
</p>