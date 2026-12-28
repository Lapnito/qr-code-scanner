# QR Reader & Code Generator : guide

Tenu à jour par le développeur (lapnito.cz s.r.o.). Vérifié dans les stores le 2026-11-27.

## De quoi ai-je besoin pour utiliser l'application ?

Il vous faut un iPhone ou un téléphone Android équipé d'un appareil photo. Aucun compte n'est nécessaire. La fiche Google Play cite deux autorisations : Camera (appareil photo), utilisée uniquement pour scanner les QR codes, et Photos/Media (photos et contenus multimédias), utilisée uniquement pour vous laisser choisir une image à scanner. Les liens d'installation se trouvent sur la page [disponibilité](availability.md).

## Comment scanner un QR code avec l'appareil photo ?

1. Installez l'application et ouvrez-la.
2. Autorisez l'accès à l'appareil photo quand le téléphone le demande.
3. Pointez le téléphone vers le QR code. Le README dit que l'application lit le code dès qu'il apparaît dans le cadre.
4. Dans la version 2.0 sur l'App Store, vous pouvez zoomer à deux doigts, toucher pour faire la mise au point et utiliser la lampe torche dans le noir.
5. Choisissez quoi faire du résultat : ouvrir le lien, le copier ou le partager.

## Comment scanner un QR code à partir d'une photo ou d'une capture d'écran ?

1. Ouvrez le sélecteur de galerie dans l'application.
2. Autorisez l'accès aux photos quand le téléphone le demande.
3. Choisissez une photo ou une capture d'écran qui contient un QR code.
4. L'application décode le code et affiche le résultat.

## Comment vérifier un lien avant de l'ouvrir ?

Regardez le lien complet que l'application affiche avant de l'ouvrir. Le README dit que l'application affiche d'abord un aperçu de l'URL. La version 2.0 sur l'App Store vérifie aussi chaque lien sur l'appareil et signale les liens raccourcis et les domaines imitant d'autres sites. La fiche Google Play donne ce conseil : soyez toujours prudent en ouvrant des liens issus de QR codes inconnus.

## Comment créer un QR code ?

Ceci concerne la version 2.0 sur l'App Store.

1. Choisissez le type de code : lien, Wi-Fi, contact, e-mail, SMS, téléphone, lieu ou événement de calendrier.
2. Saisissez le contenu.
3. Choisissez les couleurs et un style, puis vérifiez l'aperçu en direct.
4. Exportez le code en PNG ou en SVG vectoriel.

## Comment retrouver un code scanné auparavant ?

1. Ouvrez l'historique des scans. Chaque scan est enregistré sur l'appareil.
2. Recherchez l'entrée. La fiche App Store cite aussi des filtres, des favoris et des notes.
3. Supprimez des entrées une par une ou effacez tout l'historique quand vous n'en avez plus besoin, comme le décrit le README.
4. Dans la version 2.0 sur l'App Store, vous pouvez exporter l'historique en CSV ou JSON.

Voir [limites](limitations.md) pour ce qui diffère entre les deux stores.
