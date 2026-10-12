# ⚽🎬 Documentación Oficial - Proyecto GOLAZO

Bienvenido a la documentación colaborativa del proyecto **GOLAZO**.

---

## 1. Arquitectura del Sistema
El proyecto está estructurado con una arquitectura web ligera:
* **`index.html`**: Portal principal con la cartelera de estrenos de cine y eventos deportivos en vivo.
* **`login.html`**: Sistema de autenticación de usuarios.
* **`README.md`**: Resumen general y control de versiones.

---

## 2. Instrucciones de Instalación y Ejecución
Para clonar y visualizar el proyecto localmente:

\`\`\`bash
git clone https://github.com/Anto-Jaimes/GOLAZO.git
cd GOLAZO
\`\`\`

Abre `index.html` en cualquier navegador web moderno (Chrome, Edge, Firefox).

---

## 3. Flujo de Trabajo Colaborativo (Git Flow)
1. **Ramas de características**: Cada nueva funcionalidad se desarrolla en su propia rama (`feature/nombre-tarea`).
2. **Pull Requests**: No se sube código directo a `main`. Todo cambio pasa por revisión de código (Code Review).
3. **Resolución de conflictos**: Se integran los cambios de `main` con `git pull origin main` y se resuelven antes del merge final.
4. **Releases**: Cada versión aprobada se etiqueta con semantic versioning (ejemplo: `v1.0`).
