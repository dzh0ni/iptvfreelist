![logo](https://raw.githubusercontent.com/dzh0ni/iptvfreelist/refs/heads/main/Imagenes/IPTV_Free_List.png)

# 📺 IPTV Free List · Player

## 📝 Descripción

IPTV Free List · Player es un reproductor IPTV ligero y gratuito que funciona directamente en el navegador. Carga listas de canales en formato M3U y las reproduce al instante con una interfaz limpia, rápida y adaptada tanto a escritorio como a móvil.
Pensado para quien quiere ver TV online sin complicaciones: abres el index.html, pegas tu lista y a ver. Nada de apps pesadas, cuentas ni registros.


---

## 🚀 Uso

**▶️ Pruébalo online:** [**dzh0ni.github.io/iptvfreelist**](https://dzh0ni.github.io/iptvfreelist/)

O ejecútalo en local:

1. Clona o descarga el repositorio.
2. Entra en la carpeta y abre `index.html` en tu navegador.
3. No requiere servidor ni instalación.

```bash
git clone https://github.com/dzh0ni/iptvfreelist.git
cd iptvfreelist
```
4. Luego abre `IPTV_Adapter_Conversion.html` en tu navegador. ✅

---

### 📦 Descarga el ZIP

1. Ve al repositorio: [github.com/dzh0ni/iptvfreelist](https://github.com/dzh0ni/IPTV-Adapter-Conversion)
2. Clic en **`< > Code`** → **`Download ZIP`**.
3. Descomprime y abre `index.html`.

> 🔗 **Enlace directo:** `https://github.com/dzh0ni/iptvfreelist/archive/refs/heads/main.zip`

---

## 📁 Estructura del proyecto

```text
iptvfreelist/
├── Imagenes/
│   └── IPTV_Free_List.png   # Logo / banner del proyecto
├── assets          # Recurso adicionales
├── stream          # Listas publicas M3U
├── LICENSE         # Licencia del proyecto
├── README.md       # Documentación del proyecto
└── index.html      # Aplicación completa (HTML + CSS + JS)
```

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

```text
https://raw.githubusercontent.com/dzh0ni/iPTV-FREE-LIST/master/iptvfreelist.m3u
```

Esta lista se carga en **modo solo lectura**: no se puede editar ni borrar desde la interfaz, solo reproducir sus canales.

### 🔀 Cambiar la ruta o URL de la lista BASE

Mayús + clic sobre el botón BASE abre un cuadro donde puedes indicar otra ruta o URL.

- Acepta una URL completa (http / https) o una ruta relativa.
- La nueva dirección se guarda en localStorage y se recuerda en la próxima visita.
- Para volver a la lista original, deja el campo vacío y confirma.

### 🧩 Cómo se interpreta la lista

- Cada entrada se lee como canal independiente.
- El nombre del canal se toma del atributo tvg-name o, si no existe, del título tras la coma.
- La categoría se toma de group-title y alimenta el filtro de categorías.
- El logo se toma de tvg-logo (ver motor de logos más abajo).

### 📥 Añadir tu propia lista

Además de la BASE, puedes cargar listas propias de tres formas:

1. Pegar el contenido M3U directamente en el área de texto.
2. Cargar desde una URL externa.
3. Arrastrar un archivo .m3u o .m3u8 sobre la ventana.

Las listas propias se guardan aparte de la BASE, así que puedes tener ambas a la vez sin que se mezclen.

### ⚠️ Notas

- Si la lista BASE no responde, la app sigue funcionando con tus listas propias.
- Las URL deben ser accesibles públicamente; las que requieren cabeceras especiales pueden no cargar.
- Evita listas enormes (miles de canales) si notas lentitud al abrir la app.

---

## 🧩 Tecnologías

- HTML5 + CSS3 (variables, grid, dialog, backdrop-filter)
- JavaScript vanilla (sin frameworks)
- hls.js
- Font Awesome 6
- images.weserv.nl (proxy de imágenes)

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si tienes ideas para mejorar este repositorio o encuentras algún problema, siéntete libre de abrir un pull request o issue.
Al enviar una contribución aceptas que se publique bajo la licencia de este repositorio.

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