# Simulador Web DP-700 — Microsoft Fabric Data Engineer Associate

Aplicación web estática, autocontenida y preparada como PWA (*Progressive Web App*) para practicar el banco completo de **154 preguntas** del examen de certificación **Microsoft DP-700** desde ordenador y móvil, con soporte sin conexión tras la primera carga.

## Contenido del banco de preguntas

| Tipo de pregunta | Cantidad | Interacción soportada |
| :--- | :---: | :--- |
| Opción Única (normales) | 85 | Selección individual + atajos numéricos (`1`–`9`) |
| Hotspot (desplegables / tablas en imagen) | 36 | Zonas clicables exactas sobre diagrama + zoom `Ajustar / 100% / 150%` |
| Yes / No (*Does this meet the goal?*) | 13 | Selección binaria con escenario y serie de preguntas |
| Selección Múltiple | 10 | Múltiples respuestas con indicador de opciones esperadas |
| Drag & Drop | 10 | Arrastrar y soltar en PC o tocar origen/destino en móvil + vista de solución sobre el diagrama |
| **Total** | **154** | Incluye **16 preguntas con Caso de Estudio** desplegable y **275 enlaces clicables** a Microsoft Learn |

## Funcionalidades principales

- **Filtros por categoría y progreso:** practica todas las preguntas, solo las **No vistas**, **Yes / No**, **Opción Única**, **Selección Múltiple**, **Hotspot**, **Drag & Drop**, **Casos de Estudio**, **Solo Falladas**, **Marcadas** o **Con notas**.
- **Simulacro Oficial en un clic:** preset de **50 preguntas aleatorias** y **100 minutos**, con puntuación sobre **1000 puntos** (corte de aprobado en 700) y desglose por tipo de pregunta.
- **Modo Estudio y Modo Examen:** corrección inmediata con explicación detallada en Modo Estudio, o simulación cronometrada con revisión completa al finalizar en Modo Examen.
- **Buscador global (`/`):** busca por número de pregunta (`#85`) o palabra clave (`Direct Lake`, `KQL`, `ROLLUP`, `RLS`, `shortcut`) y lanza una sesión personalizada con los resultados filtrados.
- **Notas personales por pregunta:** añade recordatorios o reglas mnemotécnicas guardadas automáticamente en el navegador.
- **Sincronización PC / Móvil:** exporta e importa tu historial de aciertos, fallos, marcadas y notas en formato `.json` o copiando y pegando el código de progreso.
- **Experiencia móvil y PC:**
  - Gestos táctiles de deslizamiento lateral (izquierda/derecha) para avanzar o retroceder entre preguntas.
  - Ampliación de diagramas (`Ajustar`, `100%`, `150%`) y visor *lightbox* para imágenes del enunciado.
  - Tema oscuro (por defecto) y tema claro.
  - Instalable como app en pantalla de inicio (PWA) con funcionamiento offline mediante Service Worker (`sw.js`).

## Atajos de teclado (PC)

| Tecla | Acción |
| :--- | :--- |
| `←` / `→` | Pregunta anterior / siguiente |
| `1` – `9` | Seleccionar opción A–I |
| `Enter` | Ver / ocultar respuesta (Modo Estudio) |
| `F` | Marcar o desmarcar pregunta |
| `G` | Abrir mapa de preguntas |
| `/` | Abrir buscador global |
| `Esc` | Cerrar ventana modal o imagen ampliada |

## Estructura del repositorio

```text
.
├── index.html       # Aplicación completa (HTML, CSS, JS y banco de 154 preguntas con imágenes embebidas)
├── manifest.json    # Manifiesto PWA para instalación en móvil y escritorio
├── sw.js            # Service Worker para caché y uso sin conexión
├── .nojekyll        # Desactiva el procesado Jekyll en GitHub Pages
└── README.md        # Documentación del proyecto
```

## Despliegue

### GitHub Pages
1. Sube el contenido de esta carpeta a la rama `main` de tu repositorio en GitHub.
2. Ve a **Settings → Pages**.
3. En **Build and deployment → Branch**, selecciona `main` y la carpeta `/ (root)`, y pulsa **Save**.
4. En aproximadamente un minuto la aplicación estará disponible en `https://<tu-usuario>.github.io/<tu-repositorio>/`.

### Netlify Drop
1. Entra en `https://app.netlify.com/drop`.
2. Arrastra la carpeta del proyecto al área de carga.
3. Obtendrás una URL HTTPS inmediata compatible con instalación PWA en Android e iOS.

### Uso en red local (sin subir a internet)
```bash
python -m http.server 8000
```
Abre `http://localhost:8000` en tu PC o `http://<IP-de-tu-PC>:8000` desde el móvil conectado a la misma red Wi-Fi.

## Instalación en el móvil (PWA)
- **Android (Chrome):** abre la URL desplegada → menú `⋮` → **Añadir a pantalla de inicio / Instalar aplicación**.
- **iOS (Safari):** abre la URL desplegada → botón **Compartir** → **Añadir a pantalla de inicio**.
