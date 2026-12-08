# 🎵 Legends of Pop — Sitio Web Interactivo con Visor 3D

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

> Plataforma web interactiva y responsiva dedicada a explorar la trayectoria de 20 artistas musicales mediante biografías, líneas del tiempo, discografías, animaciones fluidas y modelos tridimensionales manipulables en el navegador.

🔗 **Demo en vivo en producción:** [legendsofpop.informatic.workers.dev](https://legendsofpop.informatic.workers.dev/)

![Vista previa de Legends of Pop](capturas/preview.jpg)

---

## 📋 Ficha Técnica del Proyecto

| Campo | Detalle |
| :--- | :--- |
| **Fecha de desarrollo** | Septiembre 2026 |
| **Modalidad** | Proyecto colaborativo (Equipo de 4 integrantes) |
| **Rol desempeñado** | Desarrollador Web y Diseñador |
| **Despliegue** | Cloudflare Workers (Edge Network) |

---

## 🎯 Problema Resuelto

Los sitios informativos sobre música suelen limitarse a texto plano o galerías estáticas poco atractivas. **Legends of Pop** resuelve la exploración cultural y visual de artistas icónicos integrando contenido editorial estructurado (biografía, cronología y discografía) con **modelos 3D interactivos (`.glb`)** y navegación accesible por teclado, manteniendo tiempos de respuesta rápidos desde el borde con Cloudflare Workers.

---

## 🏗️ Arquitectura del Sistema

```mermaid
flowchart LR
    U["Usuario (Móvil / Escritorio)"] --> CW["Cloudflare Workers (Edge)"]
    CW --> IDX["Índice Principal (index.html)"]
    IDX --> P["20 Páginas Individuales de Artistas"]
    P --> MV["Google Model Viewer (.glb 3D)"]
    P --> AN["Anime.js (Transiciones y Motion)"]
    P --> MOD["Modales Accesibles (Teclado / ARIA)"]
```

### Componentes Clave
1. **Índice Principal + 20 Vistas Dedicadas:** Arquitectura multipágina organizada para mantener consistencia visual entre los 20 perfiles de artistas.
2. **Visor 3D Nativo (`Google Model Viewer`):** Integración de **20 modelos `.glb`** con rotación, zoom e iluminación interactiva directamente en el navegador sin plugins externos.
3. **Motor de Animaciones (`Anime.js`):** Secuencias de entrada y micro-interacciones coordinadas en secciones y tarjetas.
4. **Accesibilidad Web:** Ventanas modales implementadas con soporte completo para navegación por teclado (`Tab`, `Shift+Tab`, `Escape`) y atributos semánticos.

---

## 🛠️ Stack Tecnológico

- **Estructura y Semántica:** HTML5
- **Estilos y Layout:** CSS3 (Diseño responsivo para móvil, tableta y escritorio)
- **Interactividad:** JavaScript (ES6+)
- **Librerías:** Anime.js, Google Model Viewer, Font Awesome
- **Infraestructura / Hosting:** Cloudflare Workers

---

## 🚀 Retos Técnicos Superados

- **Consistencia a escala (20 páginas):** Estandarización de componentes de biografía, línea del tiempo y discografía para un equipo de 4 desarrolladores.
- **Carga de activos 3D:** Integración ordenada de 20 modelos `.glb` preservando la fluidez visual en distintos tamaños de pantalla.
- **Accesibilidad en modales:** Implementación de controles por teclado para garantizar una experiencia usable sin depender únicamente del puntero.

---

## 📊 Resultados Verificables

- **20 páginas individuales** de artistas musicales diseñadas, estructuradas y publicadas.
- **20 modelos 3D (`.glb`)** integrados e interactivos.
- **Despliegue público activo** en [legendsofpop.informatic.workers.dev](https://legendsofpop.informatic.workers.dev/).

---

## 👤 Autoría y Contacto

**Ángel Uriel Valadez Zúñiga** — Ingeniería en Informática (ITESI)  
- Portafolio: [zglov.github.io](https://zglov.github.io/)
- LinkedIn: [linkedin.com/in/valadezangel](https://linkedin.com/in/valadezangel)
- Correo: `angelvaladez2307@gmail.com`
