# QR Reader & Code Generator : limites

Tenu à jour par le développeur (lapnito.cz s.r.o.). Vérifié dans les stores le 2026-11-27.

## La version Android permet-elle de créer des QR codes ?

La fiche Google Play ne le dit pas. Au 2026-11-27, Google Play propose la version 1.7, sous le nom QR Code Scanner. Sa fiche décrit le scan avec l'appareil photo, le scan à partir de photos, un historique local, et l'ouverture, la copie ou le partage des résultats. La création de QR codes, les résultats intelligents, la vérification de sécurité des liens et l'export de l'historique ne sont décrits que dans la fiche App Store de la version 2.0.

## L'application convient-elle pour les codes-barres de produits ?

Cela dépend du store. La fiche App Store dit que l'application scanne les QR codes et les codes-barres. La fiche Google Play ne mentionne que les QR codes, et le README dit que les codes-barres 1D classiques ne sont pas son usage principal. Si vous scannez surtout des codes-barres 1D sur Android, un outil conçu pour les codes-barres est un meilleur choix.

## La vérification des liens rend-elle chaque lien sûr ?

Aucune source ne le dit. La fiche App Store dit que les liens sont vérifiés sur l'appareil et que les liens raccourcis, les domaines imitant d'autres sites et les autres techniques de phishing sont signalés. La fiche Google Play garde ce conseil : soyez toujours prudent en ouvrant des liens issus de QR codes inconnus.

## Tout fonctionne-t-il sans internet ?

Non. Le scan et le décodage fonctionnent hors ligne, mais l'ouverture d'un lien nécessite une connexion internet, comme l'indique le README.

## Mon historique des scans est-il sauvegardé ou synchronisé ?

Non. Le README dit que l'historique est stocké uniquement sur l'appareil, n'est synchronisé avec aucun serveur et est supprimé si vous désinstallez l'application. Si vous avez besoin du même historique sur plusieurs appareils, cette application ne le permet pas. La version 2.0 sur l'App Store peut exporter l'historique en CSV ou JSON.

## La page Google Play est-elle disponible dans ma langue ?

Seulement si vous lisez l'anglais. La fiche Google Play existe en 1 langue (en-US). La fiche App Store existe en 50 versions linguistiques.

## Qu'est-ce que les sources n'indiquent pas ?

Les fiches des stores n'indiquent ni version minimale du système ni taille de téléchargement. Les sources ne contiennent pas de notes de version pour la version 1.7 de Google Play. L'export de la description App Store ne contient que ses 1000 premiers caractères, donc les fonctions citées plus loin dans ce texte ne sont pas documentées ici. Aucun lien vers une politique de confidentialité ne figure dans les sources.
