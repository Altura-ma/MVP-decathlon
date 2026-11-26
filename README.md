# Move pour Altis — maquette MVP

Prototype statique de discussion construit à partir des audios Rocket School 6 et 7.
La direction visuelle reprend des repères publics de la nouvelle identité Decathlon
(bleu énergique, mouvement, modularité et inclusion), avec un langage sport et collectif
inspiré des retours de Jason Collet en classe. Elle ne reproduit pas le logo officiel.

## Aperçu

Ouvrir `index.html` localement. Aucun backend, compte, stockage ou envoi de données.

## Écrans illustrés

- Brief individuel du matin en une minute
- Séances de préparation selon zones sollicitées
- Routines guidées avec durée et zones préparées
- Ressenti / effort personnel
- Historique et régularité, mis à jour dans la visite en cours
- Boîte à idées simulée
- Points et avantages illustratifs
- Vue agrégée santé / fatigue et alertes responsable : à concevoir avec règles de minimisation, agrégation, consentement adapté et validation juridique avant tout développement réel

Données, profil, séances, points et briefing sont fictifs. Le suivi interactif reste en mémoire de visite et disparaît au rechargement ; aucune donnée n'est stockée ou transmise. Les contenus vidéo et exercices sont des placeholders, pas des conseils médicaux ni des routines prêtes pour entrepôt.

## Références de conception

- [Identité officielle Decathlon](https://www.decathlon-united.media/app/fo-static/2024/new-identity/v1.7.1_en/) : bleu énergique, mouvement, modularité, sport accessible.
- [openGym](https://github.com/DuarteSantos8/openGym) : inspiration fonctionnelle pour routines guidées, zones musculaires sollicitées et historique personnel. Aucun code, média ou contenu d'exercice openGym repris.
- [REA](https://github.com/morluto/rea) : inspection passive de la page officielle Decathlon, puis synthèse des repères visibles et textuels.

## Déploiement Hostinger

Site statique sans compilation. Publier `index.html` dans le répertoire web du sous-domaine prévu.
