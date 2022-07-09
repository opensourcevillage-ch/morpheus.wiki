
***
# Guide d'installation - Morpheus veilles
À l’attention des utilisateurs - Version du 27 mars 2022

# Contact

| **Courriel centralisé** | morpheus.veilles@gmail.com  |
|-------------------------|-----------------------------|
| Marius Weiler           | +41 79 751 84 52            |
| Guillaume Dubuis        | +41 78 889 51 03            |

# Introduction
Conçu pour répondre aux besoins des EMS et CAT de l’association ARPEGE, cet outil permet d’assister la surveillance de nuit dans un cadre hospitalier de manière sécurisée avec une attention particulière sur le respect de la vie privée des patients et collaborateurs. 

Basé sur le logiciel libre de droit le plus utilisé en matière de domotique : Home Assistant, Morpheus Veille conjugue efficacité, autonomie et simplicité d’utilisation de manière à accompagner les nuits des veilleurs. Les modules d'extension frigate nvr, permettant la reconnaissance d’une silhouette via machine learning, ainsi que l’intégration home assistant frigate, permettant l’affichage d'une caméras lors d'un évènement, sont également utilisés. Ces logiciels libres de droit (open source) sont développés par une communauté bénévole et sont mis à disposition gratuitement (aucune licence).

Ce guide d’installation fournit les informations nécessaires à l’installation d’un kit Morpheus : Démarrage du contrôleur, connexion des caméras, et configuration de l’interface pour les utilisateurs. L’installation nécessite de bonnes connaissances informatiques (configuration réseau, modification des paramètres de Home Assistant via page web).

Les captures d’écrans contenues dans les pages qui vont suivre ont été réalisées sous le système d’exploitation Windows 10. Certaines configurations pourraient être amenées à évoluer suite à des mises à jour des différents systèmes, n’hésitez pas à remonter tout changement relatif ou difficultés rencontrées en contactant l'adresse centralisée de contact.

En cas de problème lors de l’installation, les personnes de contact pourront vous fournir un support technique payant (prix horaire fixé au cas par cas).

# Présentation du kit de base Morpheus Veilles
## Schéma réseau du kit
<<todo : schéma réseau >>
![image](https://user-images.githubusercontent.com/56079286/178107200-4ff1c25f-2f32-4782-ad9e-1a4424475dc3.png)


## Matériel dans le kit
* D’un contrôleur  (mini PC avec alimentation)
* De caméras (TAPO C100, avec alimentation)
* D’un chromecast permettant d’afficher sur un écran les images en cas d’alarme
* D’une “smart plug” : prise électrique intelligente permettant d’allumer / éteindre électriquement le contrôleur en cas de problème pour effectuer un hard reboot si indisponibilité du contrôleur.

## Matériel nécessaire non compris dans le kit
* Écran permettant d’afficher les images du chromecast lors d’une alarme.
* Tablette ou téléphone IOS ou Android permettant d’accéder aux images en cas d’alarme et de recevoir des notifications
* Prises électriques avec bouton ON/OFF permettant aux familles et aux collaborateurs de couper électriquement la caméra à tout moment et raccordements électriques supplémentaires pour l’alimentation de la caméra (230V).

## Fichiers envoyés dans le mail d’installation
* Guide d’installation (ce document) permettant l’installation par un informaticien.
* Fichier d’information sur l’installation contenant les mots de passe, et autres informations nécessaires pour la configuration : explication infomaniak et solution a réflechir

# Installation du kit

Vue d'ensemble

1. Test du kit
1. Fixation des caméras
1. Configuration des caméras
1. Configuration du contrôleur
1. Configuration de l’interface home assistant
1. Finalisation de la configuration réseau
1. Test de la solution

> Avant d’installer le kit Morpheus, préparez l'identifiants et les mot de passe pour la connexion à home-assistant.


## Test du kit

L'objectif de ce sous-chapitre est de tester le kit avant de fixer les caméras dans les chambres. 

1. Alimentez le contrôleur et les caméras avec leurs alimentations respectives.
1. Raccordez le contrôleur au réseau avec un câble Ethernet.
    > Le contrôleur et les caméras obtiennent des adresses IP par le DHCP.
1. Repérez les adresses IP du contrôleur et les caméras dans le DHCP.

    >| Matériel   | Hostname                                         |
    >|------------|--------------------------------------------------|
    >| Contrôleur | homeassistant                                    |
    >| Caméras    | C100_[6 derniers caractères de la MAC adrresse ] |

1. Accédez à home-assistant à travers un navigateur web avec le lien suivant http:\\ip_contrôleur:8123
1. Connectez-vous à home-assistant avec l'utilisateur administrateur


    > | login      | HAadmin                |
    > |------------|------------------------|
    > | password   | fournit dans l'email   |
1. Entrer dans le menu file editor, modifiez les adresses ip du contrôleur dans le fichier frigate.yaml
   1. ![image](https://user-images.githubusercontent.com/56079286/178120112-8e2fbbef-568d-4149-985b-d0860a9c8406.png)
   1. 
    > mqtt:\
    >   host: **ip_contrôleur**\
    >   port: 1883\
    >   topic_prefix: frigate\
    >   client_id: frigate\
    >   user: mqtt\
    >   password: *******
1. Entrer dans le menu file editor, modifiez les adresses ip des caméras dans le fichier frigate.yaml
    > cameras:
    >   Camera1:
    >     ffmpeg:
    >       inputs:
    >         - path: rtsp://Morpheus:8fJs0A0I6N@**ip_caméra**3:554/stream1
    >           roles:
    >             - detect
    >     detect:
    >       width: 640
    >       height: 360
    >       fps: 3

``` js
cameras:
  Camera1:
    ffmpeg:
      inputs:
        - path: rtsp://Morpheus:8fJs0A0I6N@192.168.1.193:554/stream1
          roles:
            - detect
    detect:
      width: 640
      height: 360
      fps: 3
```


1. Redémarrer le contrôleur 

## Mise en place des différents composants

### Mise en place des caméras
- Caméras déjà préconfigurées
- Fixer
- Alimenter électriquement (petite info sur la mise en place de boutons pour on off manuellement)
- Petite info sur les LEDs (pas activées etc)


1. Fixez les caméras aux murs à l'aide des vises et des gabarits de montage.
1. Raccordez les caméras avec leurs alimentations à un bloc muni d'un interrupteur.
1. Configurer les zones de détection dans home-assistant

> Les caméras sont fournies préconfigurées. Dès l'allumage, la connexion au WiFi est automatique. Les adresses IP sont fournies par le DHCP. 

> L'interrupteur permet de désactiver manuellement les caméras.

> Les LED des caméras ont été désactivées. Elles n'indiquent pas l'état de fonctionnement.


### Mise en place du contrôleur
- Câble réseau
- s'assurer que le mini pc peut communiquer avec le WLAN des caméras
- commentaire rapide sur le fait que les caméras et le contrôleur peuvent communiquer
- smart plug = prise électrique intelligente permettant de rallumer le contrôleur à distance pour les maintenances et les

1. Placez le contrôleur dans une armoire informatique.
1. Raccordez le contrôleur au réseau avec un câble Ethernet.
1. Alimentez le contrôleur avec son alimentation au travers de la smart-plug.
1. Vérifiez que le contrôleur puisse communiquer avec le WLAN/WiFi des caméras.

> Les caméras et le contrôleur communique au travers du WiFi.

> Les smart-plug, prises électriques intelligentes, permettent de rallumer le contrôleur à distance pour les maintenances et dépannages.


## Configuration réseau
- Adressage IP des caméras. Elles ont pris du DHCP vu qu'on a déjà mis le SSID
- Retrouver les adresses IP données par le DHCP
- Tester les caméras (en plus pas urgent)
- Adressage IP du contrôleur. Retrouver l'ip du controlleur
- test de fonctionnement : se connecter a l'ip avec :8123

1. Récupérez les adresses IP des caméras attribuées par le DHCP.
    * Procédure ?
1. Tester les caméras ? Avec le flux rstp (mp visible) ?
1. Récupérez l'adresse IP du contrôleur.
1. Testez la connexion au contrôleur avec le lien suivant https:\\ip_contrôleur:8123
    * Screen d'une connexion réussie


## Configuration des caméras
- partie manuel sur les caméras pour expliquer quels paramètres sont importants à mettre (config des cameras avec l'appli TAPO) (a déplacer car pour info s'ils veulent faire ça eux-meme ou refaire suite à un problème)
- Reprendre depuis notre DOC interne



## Configuration du contrôleur
- changer l'adresse IP du contrôleur dans le module MQTT
- Mise à jour IP des caméras sur frigate
- Redémarrage



## Configuration de l’interface home assistant



# Finalisation de la configuration réseau
## Blocage de l’accès internet des caméras
Le système installé sur les caméras communique avec les serveurs de TAPO pour permettre l’accès à distance. Les images étant envoyées sur des serveurs distants contrôlés par TAPO, il est nécessaire d’isoler les caméras en leur coupant tout accès à internet pour assurer la protection de la vie privée. Bien qu’un “reverse engineering” du firmware des caméras soit possible afin d’éviter l’envoi des données, cette méthode n’étant pas légale, il a été décidé de bloquer simplement l’accès pour éviter l’envoi de données. Différentes solutions permettent selon votre infrastructure informatique de réaliser cette opération, le choix vous revient.

# Test de la solution
