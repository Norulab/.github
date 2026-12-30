# Deux façons d’installer un cadran par USB

Sur Garmin, tu ajoutes un cadran au format PRG. Sur Watchy V3, la version hors ligne de Papier remplace le micrologiciel. Vérifie ton modèle avant de télécharger.

## Garmin · Phosphore

1. Branche la montre en USB. Cherche la référence **Model/PartNumber** dans `GARMIN/GarminDevice.xml`.
2. Ouvre le [sélecteur de Phosphore](https://norulab.com/garmin-watch-faces/fr/phosphore/#usb) et cherche cette référence. Par exemple, **006-B4643-00** correspond à la Venu 4 de 45 mm.
3. Décompresse le [ZIP Phosphore 1.5.0](https://norulab.com/garmin-watch-faces/assets/phosphore-usb-1.5.0.zip). Pour cet exemple, choisis `venu445mm/PHOSPHOR.prg`. Les 151 programmes portent le même nom dans des dossiers distincts.
4. Dans wfbInstaller, sélectionne uniquement le PRG correspondant. Tu peux aussi [installer Phosphore gratuitement depuis Connect IQ](https://apps.garmin.com/apps/c723a861-e163-45ce-8c21-cf5db0dd4d82).

## Watchy V3 · Papier hors ligne

Cette préversion requiert une **Watchy V3 avec ESP32-S3 et 8 Mo de mémoire flash**. La compilation est vérifiée. Le démarrage sur une V3 physique reste à tester.

1. Ouvre le [guide Norulab](https://norulab.com/fr/cadrans/#papier-watchy-v3-usb) et branche la montre avec un câble USB de données.
2. Cherche Papier dans la [galerie SQFMI](https://watchy.sqfmi.com/watchfaces). Choisis une seule méthode, Flash ou ESP Launchpad. La [version 1.0.1](https://github.com/Norulab/watchy-papier/releases/tag/v1.0.1-watchy-v3-offline) contient le micrologiciel et le code source.
3. Dans **Menu → Set Time**, Down augmente la valeur, Up la diminue et Back revient au champ précédent. Appuie sur Menu pour avancer, puis sur Menu au champ du jour pour enregistrer.

[Autres cadrans Norulab](https://norulab.com/fr/cadrans/)
