# Cuisinote — données publiques

Dépôt de distribution des fichiers statiques utilisés par Cuisinote. Le code
de l’application reste dans le dépôt `feed-me`.

## Catalogue Open Food Facts — France

Le catalogue SQLite complet est distribué comme **asset de GitHub Release**,
pas comme fichier suivi dans Git. Le dépôt doit être public pour que Cuisinote
puisse le télécharger sans jeton ni connexion utilisateur.

- Nom de l’asset : `off_france.sqlite`
- URL stable prévue : `https://github.com/nagashi59/cuisinote-data/releases/latest/download/off_france.sqlite`
- Tag de release conseillé : `catalogue-AAAA-MM-JJ`
- Fichier local de préparation : `catalogues/france/off_france.sqlite`

Le fichier SQLite est volontairement ignoré par Git. Ne pas contourner cette
règle avec Git LFS : joindre le fichier à la release. Chaque note de release
doit préciser au minimum la date réelle de l’export source, le format du
catalogue, le nombre de produits, la taille et le SHA-256 de l’asset, ainsi que
les informations de provenance et de licence.

## Préparer une release

1. Générer et vérifier le catalogue avec les outils du dépôt `feed-me`.
   N’indiquer que la date `Last-Modified` réelle du dump Open Food Facts.
2. Copier le fichier vérifié dans `catalogues/france/off_france.sqlite`.
3. Créer une release stable avec un tag daté et joindre ce fichier comme asset.
   Ne pas publier une release brouillon ou préliminaire comme dernière version
   destinée à l’application.
4. Vérifier que l’URL stable ci-dessus renvoie directement le fichier SQLite,
   sans page HTML ni connexion, puis relever le SHA-256 pour les notes.

Le catalogue peut approcher 200 Mio ; il reste très inférieur à la limite
documentée de 2 Gio par asset GitHub Release. Ne pas le commiter dans le dépôt
ni l’intégrer au paquet de l’application.

## Licence et attribution

Le catalogue est une base adaptée à partir des données Open Food Facts. Voir
[LICENSES.md](LICENSES.md) pour la provenance, l’attribution et les licences
applicables au fichier distribué.
