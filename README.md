# Napolitansk pizzadej PWA

## Udgiv gratis med GitHub Pages
1. Opret et nyt repository på GitHub.
2. Upload alle filer og mappen `icons` fra denne pakke til roden af repositoryet.
3. Gå til **Settings > Pages**.
4. Under **Build and deployment**, vælg **Deploy from a branch**.
5. Vælg branchen `main` og mappen `/ (root)`, og tryk **Save**.
6. Åbn den viste HTTPS-adresse i Safari på iPhone.
7. Tryk **Del > Føj til hjemmeskærm**.

PWA-installation og service workers kræver HTTPS. GitHub Pages leverer HTTPS automatisk.

## Lokal test
En service worker virker ikke ved blot at åbne `index.html` som en lokal fil. Servér mappen via en lokal webserver, fx `python3 -m http.server 8000`, og åbn `http://localhost:8000`.
