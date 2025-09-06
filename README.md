# Azure y sus nubes — Sitio web (HTML + CSS)

Este repositorio contiene un sitio web sencillo y responsivo sobre **Microsoft Azure** y los **modelos de nube**. Incluye un resumen de **Git** y **GitHub** y una guía paso a paso para instalar herramientas y publicar el proyecto con **GitHub Pages**.

## 1) Estructura del proyecto

```
azure-nubes/
├─ index.html
├─ styles.css
├─ assets/
│  ├─ nube.svg
│  └─ perfil-placeholder.png
└─ README.md
```

- **Encabezado**: título y menú de navegación con 4 enlaces.
- **Cuerpo**: texto informativo, lista de servicios, lista numerada de modelos de nube e **imágenes** (nube.svg y un *placeholder* de tu perfil).
- **Pie de página**: contacto y lugar para el enlace público de tu proyecto.
- **Estilos**: `styles.css` aplica colores, tipografías y diseño responsivo sin JavaScript.

---

## 2) Instalación de herramientas

> **Windows** es la plataforma más común para este curso. Si usas macOS o Linux, los enlaces también están incluidos.

### Visual Studio Code
1. Descarga desde: https://code.visualstudio.com/download
2. Ejecuta el instalador (**User Installer**) y sigue los pasos por defecto.
3. Abre VS Code y agrega extensiones útiles (HTML, CSS, Live Server).
4. Verifica que abre correctamente y que puedes abrir la carpeta del proyecto.

### Node.js y npm
> Para este proyecto **no es obligatorio** Node.js, pero lo instalamos para familiarizarnos con el entorno moderno de desarrollo front‑end.
1. Descarga un instalador LTS desde: https://nodejs.org/en/download/
2. Instala con opciones por defecto.
3. Verifica en la terminal (PowerShell o CMD):
   ```bash
   node -v
   npm -v
   ```
   Si prefieres un gestor de versiones (recomendado por npm), revisa **nvm** más adelante.

### Git
1. Descarga **Git for Windows**: https://git-scm.com/downloads
2. Ejecuta el instalador y acepta las opciones predeterminadas.
3. Verifica:
   ```bash
   git --version
   ```
4. Configura tu identidad (sólo una vez):
   ```bash
   git config --global user.name "Tu Nombre"
   git config --global user.email "tu-email@example.com"
   ```

---

## 3) Investigación: Git y GitHub (resumen)

- **Git** es un sistema de control de versiones **distribuido**. Permite crear *commits*, trabajar con *branches*, fusionar (*merge*) cambios y colaborar de forma eficiente.
- **GitHub** es una plataforma para **alojar repositorios Git** en la nube y colaborar (issues, pull requests, revisiones, wikis). También ofrece **GitHub Pages** para publicar sitios estáticos.
- Flujo típico:
  1. Inicializas un repo (`git init` o lo clonas).
  2. Haces cambios → `git add` → `git commit`.
  3. Sincronizas con remoto (`git push`/`git pull`).
  4. Trabajas en ramas y abres Pull Requests para revisiones.

**Comandos básicos**:
```bash
git init
git add .
git commit -m "Primer commit: sitio Azure"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/azure-nubes.git
git push -u origin main
```

---

## 4) Crear tu perfil de GitHub y adjuntar evidencia

1. Crea tu cuenta: https://github.com/ (botón **Sign up**).
2. Sube tu **foto** en *Settings → Public profile → Profile Picture*.
3. Toma una **captura de pantalla** de tu perfil ya creado.
4. Guarda esa imagen en `assets/` con el nombre **perfil-github.png**.
5. Si quieres, abre `index.html` y cambia la ruta/etiqueta de la imagen para que apunte a tu captura en lugar del *placeholder*.

> En el sitio dejé `assets/perfil-placeholder.png` para que veas dónde va la evidencia. ¡Reemplázalo por tu captura!

---

## 5) Subir el trabajo a GitHub

1. En GitHub, crea un repositorio público llamado **azure-nubes** (o el nombre que prefieras).
2. En tu carpeta local del proyecto, ejecuta:
   ```bash
   git init
   git add .
   git commit -m "Primer commit: sitio Azure"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/azure-nubes.git
   git push -u origin main
   ```
3. Abre el enlace público de tu repo y cópialo en el pie de página de `index.html`.

---

## 6) Publicar con GitHub Pages (opcional pero recomendado)

1. En el repositorio, ve a **Settings → Pages**.
2. En **Build and deployment**, selecciona: **Deploy from a branch**.
3. En **Branch**, elige **main** y **/ (root)**. Guarda.
4. Espera a que se genere la página. La URL tendrá este formato:
   ```
   https://TU-USUARIO.github.io/azure-nubes/
   ```
5. Agrega esa URL en el pie de página de `index.html` y en este README.

---

## 7) Cómo ejecutar localmente

Abre `index.html` con tu navegador. Si instalaste la extensión **Live Server** de VS Code, puedes abrir una vista en caliente.

---

## 8) Personaliza

- Cambia el correo y el nombre del pie de página.
- Agrega más secciones (por ejemplo, **Precios**, **Certificaciones**, **Casos de uso**).
- Sustituye la paleta de colores en `styles.css` según tus gustos institucionales.

---

## 9) Licencia

Este proyecto se comparte bajo licencia MIT. Úsalo y modifícalo libremente para fines educativos.