> [!IMPORTANT]
> Pour modifiez le site ou le mettre à jour en suivant ces méthodes, vous devez disposez de **droits d'accès** au CMS du site national, ou avoir crée un site similaire.


> [!CAUTION]
> Ces procédures ne fonctionneront sur les sites locaux ou thématiques que si vous avez [installé le CMS](#Installation) comme expliqué dans ce wiki et crée des pages et des rubriques similaires à celles du site national. 

> [!CAUTION]
> N'effectuez QUE les actions explicitées ici (pour l'instant). n'utilisez que les fonctions décrites dans ce mode d'emploi, n'allez pas tout casser parce que vous avez des droits d'admin qui vous permettent de faire d'autres choses, encore inutiles pour l'instant, mais qui serviront bientôt.

# Visuels
Pour ajouter de nouvelles images à la page Visuels, deux méthodes:

## 1. Depuis l'article "Visuels"
Allez sur l'article "Visuels" dans la partie privée du site (back-office, en anglais), et ajoutez-lui des documents de type image, en allant en bas de la page.
> [!IMPORTANT]
> N'oubliez pas d'aller renseigner le champ Descriptif du document ! 


## 2. Depuis la médiathèque
Cliquez sur le menu "Édition -> Documents" pour accéder à la médiathèque, allez en bas de la page, et ajoutez de nouvelles images. Vous pouvez en ajouter plusieurs d'un coup.

> [!IMPORTANT]
> Renseignez les champs Nom et Descriptif du document, celà facilitera les recherches ! (c'est l'un des intérêts d'utiliser un CMS)

Et associez le document à l'article "Visuels", en cliquant sur le lien ```Ajouter``` du cadre "Ce document est lié à"

<img width="804" height="257" alt="Screenshot 2025-08-28 at 07-13-29 10s25 Grève party" src="https://github.com/user-attachments/assets/e2976e2c-2880-4440-9691-f3c2d5df7f0d" />



# Doléances
Pour ajouter une doléance, ajouter un article dans la rubrique ```Doléances```. Donnez lui un titre, qui facilitera les recherches, mais qui n'est pas affiché.

# Groupes
Pour ajouter un lien vers un réseau social ou un site web d'un groupe:

1. Allez dans le rubrique parente. Pour un groupe départemental, par exemple, c'est la rubrique régionale. Pour un groupe local, c'est le département.



2. En bas de la page, cliquez sur **Référencer un site**
<img width="1139" height="532" alt="Screenshot 2025-08-28 at 07-16-31 10s25 Doubs" src="https://github.com/user-attachments/assets/cbb8498e-353e-4c75-8083-93033ed89ab4" />



3. Renseignez l'adresse internet (URL), le nom du site (Telegram Doubs, par exemple), et dans le champ Description du site, rentrez les informations suivantes, séparées par une virgule, sans espaces:
- pour un site non géolocalisé : un code de type de site suffit.
- pour un site géolocalisé : code de type de site, latitude, longitude

> [!IMPORTANT]
> Le code de type détermine l'icône affichée sur le site et, le cas échéant, sur la carte. Il peut prendre l'une des valeurs suivantes:
> - bluesky   
> - facebookp (pour une **page** Facebook)
> - facebookg (pour un **groupe** Facebook)
> - instagram
> - piaille
> - signal
> - site
> - telegram
> - tiktok
> - twitter



4. Cliquez sur **Enregistrer**

Vous verrez alors une page de ce genre :
<img width="1139" height="545" alt="Screenshot 2025-08-28 at 07-32-18 10s25 Telegram Doubs" src="https://github.com/user-attachments/assets/c4dbea56-6bdf-4365-ada0-de363cc98661" />



5. Ajoutez un mot-clé existant (indispensable pour les sites géoréférencés qui doivent être affichés sur la carte), en en sélectionnant un dans la liste puis en cliquant sur **Ajouter**.

<img width="778" height="222" alt="Screenshot 2025-08-28 at 07-37-21 10s25 Telegram Doubs" src="https://github.com/user-attachments/assets/8d850e3d-1683-4b39-9116-fbfa815df61f" />



6. Publiez le site, en passant son statut à "Publié" :

<img width="300" height="394" alt="Screenshot 2025-08-28 at 07-38-54 10s25 Telegram Doubs" src="https://github.com/user-attachments/assets/67f010d1-551a-4b2c-9561-1547e84a7524" />


Voilà, c'est fait ! Les explications ci-dessus sont très détaillées, mais ne vous inquiétez pas, ça va bien plus vite à faire qu'à expliquer ;-)

> [!Tip]
> Pour trouver la latitude et la longitude d'un lieu, vous pouvez utilisez à peu près n'importe quel site cartographique : elle s'affiche dans la barre d'adresse, d'où vous n'avez qu'à la copier/coller après avoir zoomé sur le lieu.



Exemple avec OpenStreetMap : 

<img width="807" height="452" alt="Screenshot_20250828_075320" src="https://github.com/user-attachments/assets/d44bc76a-4e5c-4bf1-8344-6b5dbdcfb7c7" />


Attention, si vous faites un copié/collé, il faut remplacer le "/" entre longitude et latitude par une ",", dans ce cas.



Exemple avec Google Map : 

<img width="918" height="496" alt="Screenshot_20250828_075043" src="https://github.com/user-attachments/assets/bd81e21a-4f89-4f13-b89a-5872a0e8d7ee" />

> [!NOTE]
> Une simplification prévue sera d'ajouter une carte interactive directement dans le site, pour ne pas avoir à saisir à la main la latitude et la longitude. En attendant, cette procédure permet déjà d'alimenter la carte automatiquement à partir du site.


# Actions
1. Pour annoncer une action, publiez DANS LA BONNE RUBRIQUE (Département pour une action décidée par un groupe départemental, par exemple) un article décrivant l'action à venir, et, si et seulement l'action doit être affichée sur la carte, renseignez le champ **Descriptif rapide** ainsi : ```action,latitude,longitude```

"action" affichera un pictogramme générique, sur la carte. Il est possible (et prévu) de proposer d'autres pictogrammes, mais celà n'a pas encore débattu, et la liste des autres choix possibles n'est pas encore arrếtée. 

2. Ajoutez à l'article le mot-clé "action", et publiez-le.

3. Changez sa date pour lui attribuer la date de l'action. (ça n'est pas encore utilisé mais ça permettra d'afficher les actions dans un agenda, en plus de la carte)