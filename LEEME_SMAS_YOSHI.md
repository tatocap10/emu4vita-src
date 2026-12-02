# SMAS + Yoshi Island - Burbujas Vita (ChimeraSNES/Emu4Vita)

Esta carpeta contiene el código fuente ya modificado para generar **2 burbujas** en PS Vita:

1. **Super Mario All-Stars** (`SMASVITA1`)
   - ROM esperada en Vita: `ux0:roms/Super Mario All-Stars + Super Mario World (USA).sfc`
2. **Yoshi's Island** (`YOSHVITA1`)
   - ROM esperada en Vita: `ux0:roms/Super Mario World 2 - Yoshi's Island (U) (V1.1).smc`

Cada app abre directamente la ROM (auto-boot), con nombre e iconos personalizados.

## Qué modifiqué

- `source/frontend/init.c`: auto-arranque si se define `AUTO_BOOT_ROM_PATH`.
- `apps/smas/`: app personalizada SMAS (título, ID, iconos, livearea, ruta ROM).
- `apps/yoshiisland/`: app personalizada Yoshi's Island.
- `.github/workflows/build.yml`: workflow para compilar VPKs en GitHub Actions.

## Opción recomendada: compilar con GitHub Actions (sin instalar VitaSDK)

1. Crea un repositorio nuevo en GitHub (puede ser privado).
2. Sube **todo el contenido** de esta carpeta al repo (incluyendo `.github/workflows/build.yml`).
3. En GitHub, ve a **Actions** > **Build VPKs** > **Run workflow** (o haz un push).
4. Cuando termine, descarga el artifact **vpk-builds**. Dentro vienen los `.vpk`.

## Opción local: compilar en tu PC (requiere VitaSDK)

1. Instala [VitaSDK](https://vitasdk.org/) y asegúrate de tener `arm-vita-eabi-gcc`, `vita-mksfoex`, `vita-make-fself`, `zip` en PATH.
2. En una terminal, desde esta carpeta:
   ```bash
   cd apps/smas
   make -j4
   ```
   Esto genera el VPK en `releases/Emu4Vita_v1.02/SMAS_v1.02.vpk` (o ruta similar según el Makefile).
3. Para Yoshi:
   ```bash
   cd ../yoshiisland
   make -j4
   ```

## Instalar en PS Vita

1. Copia los `.vpk` a `ux0:data/` (por FTP/USB con VitaShell).
2. En VitaShell, instala cada VPK.
3. Verifica que las ROMs estén en las rutas exactas indicadas arriba.
4. Abre la burbuja desde LiveArea: debe entrar directo al juego.

## Notas

- Guarda partidas/estados en: `ux0:data/EMU4VITA/smas/` y `ux0:data/EMU4VITA/yoshiisland/`.
- Si cambias la ubicación/nombre de la ROM, edita la línea `CFLAGS += -DAUTO_BOOT_ROM_PATH=...` en `apps/smas/Makefile` o `apps/yoshiisland/Makefile` y vuelve a compilar.
- Si la instalación del VPK da error en 3.65, es un problema de firma/compatibilidad del entorno; avísame y lo revisamos.
