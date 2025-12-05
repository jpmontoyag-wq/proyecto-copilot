# Blog: Grafos (Estructura de Datos)

Este repositorio contiene un blog técnico estático (HTML/CSS) con artículos introductorios sobre Grafos. Está preparado para publicarse con GitHub Pages.

Archivos clave:
- `index.html` — Página principal del blog.
- `css/styles.css` — Estilos.
- `posts/post1.html` — Introducción a los grafos (nodos, aristas, tipos).
- `posts/post2.html` — Representación: lista y matriz de adyacencia.
- `posts/post3.html` — Algoritmos: BFS y DFS.

Instrucciones rápidas para publicar en GitHub Pages (PowerShell):

1) Inicializar repositorio local (si no existe):

```powershell
cd C:\Users\NuevoPc\Documents\proyecto-copilot
git init
git add .
git commit -m "Inicial: blog Grafos"
```

2) Crear repo en GitHub (puedes usar la web) y añadir remoto. Sustituye `<URL-REMOTE>` por la URL del repositorio remoto:

```powershell
git remote add origin <URL-REMOTE>
git branch -M main
git push -u origin main
```

3) Activar GitHub Pages:
- Ve a la página del repositorio en GitHub → Settings → Pages.
- Elige la rama `main` y la carpeta `/ (root)` y guarda.
- GitHub generará una URL tipo `https://<tu-usuario>.github.io/<repo>/` — ese es el link que debes subir.

4) (Alternativa) Publicar desde la rama `gh-pages` con `gh` CLI:

```powershell
gh repo create <repo-name> --public --source=. --remote=origin
git push -u origin main
gh pages enable --branch main --path /
```

Prueba local: abre `index.html` en tu navegador o ejecuta un servidor local:

```powershell
python -m http.server 8000
```

Luego abre `http://localhost:8000` en tu navegador.

Si quieres, puedo:
- Generar los commits locales y darte los comandos exactos.
- Preparar un archivo `CNAME` o añadir mejoras visuales.
- Crear una imagen de portada o añadir meta tags para SEO.
