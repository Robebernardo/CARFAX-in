# RobeToyota – Carfax VIN Finder (sin pop-ups)
- Abre CARFAX por Año/Marca/Modelo (y por Trim si aplica) **en la misma pestaña** para evitar bloqueos en iPad/Chrome.
- Decodifica VIN con API pública NHTSA vPIC. Millaje sugerido (±10% y ±5k) para filtrar en Carfax.

## Publicación (GitHub Pages)
1. Crea el repo `carfax-vin-app` en tu usuario `robebernardo`.
2. Sube `index.html`, `manifest.json` y `favicon.png`.
3. Settings → Pages → Deploy from a branch → Branch: `main` → Folder: `/`.
4. URL: https://robebernardo.github.io/carfax-vin-app/

## Uso
1. Pega VIN y (opcional) millaje.
2. **Buscar similares en CARFAX** → abre Y/M/M en la misma pestaña. (También copia el enlace al portapapeles.)
3. **Abrir por Trim** → si tu VIN trae Trim (XLE, Limited, etc.), abre ese listado.