# Dues maneres d’instal·lar una esfera per USB

A Garmin, afegeixes una esfera en format PRG. A Watchy V3, la versió sense connexió de Papier substitueix el microprogramari. Comprova el model abans de descarregar res.

## Garmin · Phosphore

1. Connecta el rellotge per USB. Cerca la referència **Model/PartNumber** a `GARMIN/GarminDevice.xml`.
2. Obre el [selector de Phosphore](https://norulab.com/ca/esferes/colleccio-garmin/phosphore/#usb) i cerca la referència. Per exemple, **006-B4643-00** correspon a la Venu 4 de 45 mm.
3. Descomprimeix el [ZIP de Phosphore 1.5.0](https://norulab.com/garmin-watch-faces/assets/phosphore-usb-1.5.0.zip). En aquest exemple, tria `venu445mm/PHOSPHOR.prg`. Els 151 programes tenen el mateix nom en carpetes diferents.
4. A wfbInstaller, selecciona només el PRG corresponent. També pots [instal·lar Phosphore gratuïtament des de Connect IQ](https://apps.garmin.com/apps/c723a861-e163-45ce-8c21-cf5db0dd4d82).

## Watchy V3 · Papier sense connexió

Aquesta versió preliminar requereix una **Watchy V3 amb ESP32-S3 i 8 MB de memòria flaix**. La compilació està verificada. Cal provar l’arrencada en una V3 física.

1. Obre la [guia de Norulab](https://norulab.com/ca/esferes/#papier-watchy-v3-usb) i connecta el rellotge amb un cable USB de dades.
2. Cerca Papier a la [galeria de SQFMI](https://watchy.sqfmi.com/watchfaces). Tria un sol mètode, Flash o ESP Launchpad. La [versió 1.0.1](https://github.com/Norulab/watchy-papier/releases/tag/v1.0.1-watchy-v3-offline) inclou el microprogramari i el codi font.
3. A **Menu → Set Time**, Down augmenta el valor, Up el redueix i Back torna al camp anterior. Prem Menu per avançar i torna a prémer-lo al camp del dia per desar els canvis.

[Més esferes de Norulab](https://norulab.com/ca/esferes/)
