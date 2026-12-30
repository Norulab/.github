# Dos formas de instalar una esfera por USB

En un Garmin, el archivo PRG se añade como esfera. En Watchy V3, la versión sin conexión de Papier sustituye el firmware. Comprueba el modelo antes de descargar nada.

## Garmin · Phosphore

1. Conecta el reloj por USB. Busca la referencia **Model/PartNumber** en `GARMIN/GarminDevice.xml`.
2. Abre el [selector de Phosphore](https://norulab.com/garmin-watch-faces/es/phosphore/#usb) y busca esa referencia. Por ejemplo, **006-B4643-00** corresponde a la Venu 4 de 45 mm.
3. Descomprime el [ZIP de Phosphore 1.5.0](https://norulab.com/garmin-watch-faces/assets/phosphore-usb-1.5.0.zip). Para ese ejemplo, el archivo es `venu445mm/PHOSPHOR.prg`. El ZIP contiene 151 programas con el mismo nombre en carpetas distintas.
4. Selecciona solo el PRG correspondiente en wfbInstaller. Si prefieres la tienda, [Phosphore está disponible gratis en Connect IQ](https://apps.garmin.com/apps/c723a861-e163-45ce-8c21-cf5db0dd4d82).

## Watchy V3 · Papier sin conexión

Esta versión preliminar requiere **Watchy V3 con ESP32-S3 y 8 MB de memoria flash**. La compilación está verificada. El arranque en una V3 física sigue pendiente de prueba.

1. Abre la [guía de instalación de Norulab](https://norulab.com/es/esferas/#papier-watchy-v3-usb). Conecta el reloj con un cable USB de datos.
2. Busca Papier en la [galería de SQFMI](https://watchy.sqfmi.com/watchfaces). Elige un solo método de instalación, Flash o ESP Launchpad. La [versión 1.0.1](https://github.com/Norulab/watchy-papier/releases/tag/v1.0.1-watchy-v3-offline) incluye el firmware y el código fuente.
3. En **Menu → Set Time**, Down aumenta el valor, Up lo reduce y Back vuelve al campo anterior. Pulsa Menu para avanzar y vuelve a pulsarlo en el campo del día para guardar.

[Más esferas de Norulab](https://norulab.com/es/esferas/)
