# Danfilez Explorer

Administrador de archivos para Android (Kotlin + Jetpack Compose). Mismo nombre, paquete
(`com.danfilez.explorer`) y logo que la versión original.

## Cómo compilar con GitHub
1. Sube **todo el contenido** de esta carpeta a la raíz de tu repositorio (rama `main`).
2. GitHub Actions ejecuta `.github/workflows/build.yml` solo (o: pestaña *Actions* → *Build APK* → *Run workflow*).
3. Al terminar, abre la ejecución y descarga el artefacto **DanfilezExplorer-debug** (contiene `app-debug.apk`).

No necesita `gradlew`: el workflow instala Gradle 8.9 con JDK 17.

## Estructura
```
app/src/main/java/com/danfilez/explorer/
├── MainActivity.kt
├── data/   Models, Categories (las 20 del logo), Prefs, StorageInfo,
│           FileOps (copiar/mover/zip/unzip), TrashStore, Indexer
└── ui/     App (permisos + navegación), AppViewModel, Theme, Util,
            Components, Dialogs, HomeScreen, BrowserScreen, CategoryScreen,
            TrashScreen, ViewerScreens (editor de texto + visor de imágenes), SettingsScreen
```

## Funciones
- Inicio con almacenamiento (interno y SD) y las 20 categorías del logo con contador
- Explorador: lista/cuadrícula, ruta navegable, búsqueda recursiva, ordenar, ocultos
- Selección múltiple: copiar, mover, pegar, renombrar, compartir, comprimir ZIP, extraer ZIP, propiedades
- Nueva carpeta / nuevo archivo, favoritos, papelera con restaurar y vaciar
- Editor de texto/código integrado y visor de imágenes con zoom y deslizamiento
- Miniaturas de imágenes y videos, tema claro/oscuro/sistema
