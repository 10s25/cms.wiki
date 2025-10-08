Pour installer ce CMS dans un site du 10 septembre 2025:

### Prérequis
- un **site** "Indignons-nous" : voir https://github.com/10s25/site/wiki
- un **hébergement** avec le langage php.
- un compte **mail**, pour créer votre compte "webmestre".
- et en option, mais recommandée, une **base de données** MySQL (ou MariaDB)

# Installation
### Installer SPIP
Téléchargez le fichier ```https://get.spip.net/spip_loader.php``` et uploadez-le dans le dossier /cms de votre site,
accédez-y avec votre explorateur web, et suivez les instructions.



### Installer les plugins suivants

_(avec le gestionnaire de plugins)_

* [```Notation```](https://contrib.spip.net/Notation-d-elements-SPIP)
* [```OEmbed```](https://contrib.spip.net/oEmbed-4407)
* [```Social tags```](https://contrib.spip.net/Social-tags)



### Installer le plugin ```10s25```

_(Optionnel: seulement si vous voulez copier le site national. Vous pouvez aussi choisir de personnaliser votre site autrement)_

Copiez ou liez le dossier ```/cms/plugins/10s25``` dans votre site, puis activez ce plugin.

> [!TIP]
> Si vous l'installez en local pour contribuer aux développements, préférez un lien symbolique, afin de garder séparées vos arborescences GIT.

À ce stade, votre site est installé et fonctionnel.
Vérifiez en accédant à la page ```https://```_nom_de_domaine.tld_```/cms/?page=visuels```

Mais il ne contient pas encore de données, ni les images du CMS source. 

Pour récupérer les images, téléchargez le dossier ```/IMG``` du site que vous clonez.

Et téléchargez une sauvegarde de sa base de données. Il en existera bientôt une version "dev" expurgée des données personnelles et/ou sensibles.


# Sauvegardes automatiques

Pour sauvegarder automatiquement les documents et la base de données, installez et configurez les plugins [Dumpauto](https://contrib.spip.net/Dumpauto-5560) et [Mes fichiers](https://contrib.spip.net/Mes-Fichiers-2).