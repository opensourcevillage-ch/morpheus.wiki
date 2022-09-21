# Bienvenue sur le Wiki de Morpheus.

![morpheus](https://user-images.githubusercontent.com/22891174/191594756-217eacdd-8e01-46bb-bc79-fbfbae607e46.jpg)


Pour accéder à la documentation d'installation : [Cliquez-ici - Guide d'installation](https://github.com/opensourcevillage-ch/morpheus/wiki/Guide-d'installation)

Pour accéder au mode d'emploi : [Cliquez-ici - Mode d'emploi](https://github.com/opensourcevillage-ch/morpheus/wiki/Mode-d'emploi)


# Contacts
| **Courriel centralisé** | morpheus.veilles@gmail.com  |
|-------------------------|-----------------------------|
| Marius Weiler           | +41 79 751 84 52            |
| Guillaume Dubuis        | +41 78 889 51 03            |


Ce Wiki fournit les informations nécessaires à l’installation d’un kit Morpheus : Démarrage du contrôleur, connexion des caméras, et configuration de l’interface pour les utilisateurs.

Certaines configurations pourraient être amenées à évoluer suite à des mises à jour des différents systèmes, n’hésitez pas à remonter tout changement relatif ou difficultés rencontrées en contactant l'adresse centralisée de contact.

En cas de problème lors de l’installation, les personnes de contact pourront vous fournir un support technique (prix horaire à définir).

# Introduction
Conçu pour répondre aux besoins des EMS et CAT de l’association ARPEGE, cet outil permet d’assister la surveillance de nuit dans un cadre hospitalier de manière sécurisée avec une attention particulière sur le respect de la vie privée des patients et collaborateurs.

Basé sur le logiciel libre de droit le plus utilisé en matière de domotique : Home Assistant, Morpheus Veille conjugue efficacité, autonomie et simplicité d’utilisation de manière à accompagner les nuits des veilleurs. Les modules d'extension frigate nvr permettant la reconnaissance d’une silhouette via machine learning, ainsi que l’intégration "home assistant frigate" permettant l’affichage d'une caméra lors d'un évènement, sont également utilisés. Ces logiciels libres de droit sont développés par une communauté de developeurs et sont mis à disposition sans licence.

# Sécurité des données
Les flux vidéo sont cryptés et circulent sur un sous réseau sécurisé. Dans aucun cas, les images ne quittent le bâtiment. En effet, la reconnaissance d'image est effectuée à l'interne sur le contrôleur et les caméras n'ont pas d'accès à internet. Ni les caméras, ni le contrôleur n'enregistrent des images.

# Présentation du kit de base Morpheus Veilles
## Schéma réseau du kit
![image](https://user-images.githubusercontent.com/56079286/178107200-4ff1c25f-2f32-4782-ad9e-1a4424475dc3.png)


## Matériel dans le kit
* D’un contrôleur  (mini PC avec alimentation)
* De caméras (TAPO C100, avec alimentation, visses de fixation et gabarit de montage)
* D’un chromecast permettant d’afficher sur un écran les images en cas d’alarme (avec alimentation)

## Matériel nécessaire non compris dans le kit
* Écran permettant d’afficher les images du chromecast lors d’une alarme.
* Tablette ou téléphone IOS ou Android permettant d’accéder aux images en cas d’alarme et de recevoir des notifications
* Prises électriques avec bouton ON/OFF permettant aux familles et aux collaborateurs de couper électriquement la caméra à tout moment et raccordements électriques supplémentaires pour l’alimentation de la caméra (230V).

## Fichiers envoyés dans le mail d’installation
* Guide d’installation (ce document) permettant l’installation par un informaticien.
* Fichier d’information sur l’installation contenant les mots de passe, et autres informations nécessaires pour la configuration