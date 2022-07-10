À l’attention des utilisateurs - Version du 27 mars 2022
# Contact
| **Courriel centralisé** | morpheus.veilles@gmail.com  |
|-------------------------|-----------------------------|
| Marius Weiler           | +41 79 751 84 52            |
| Guillaume Dubuis        | +41 78 889 51 03            |

# Installation du kit
## Étapes
1. Branchements et adresses IP
2. Configuration de home assistant
3. Configuration des caméras
4. Finalisation de la configuration réseau
5. Fixation des caméras
6. Modifier les zones de détection
7. Test de la solution


## Branchements et adresses IP
1. Alimentez le contrôleur, les caméras ainsi que le chromecast avec leurs alimentations respectives.
1. Raccordez le contrôleur au réseau avec un câble Ethernet.
    > Le contrôleur et les caméras obtiennent des adresses IP par le DHCP.
1. Sur le DHCP, fixez les adresses IP (réservations) du contrôlleur, des caméras, ainsi que du chromecast
1. Repérez et listez les adresses IP du contrôleur et les caméras dans le DHCP

    >| Matériel | Hostname | @ip                                          |
    >|-|-|-|
    >| Controleur | homeassistant | 192.168.1.x |
    >| ChromeCast | Chromecast | 192.168.1.x |
    >| Camera1 | C100_xxxxxx | 192.168.1.x |
    >| Camera2 | C100_xxxxxx | 192.168.1.x |
    >| Camera3 | C100_xxxxxx | 192.168.1.x |
    >| Camera4 | C100_xxxxxx | 192.168.1.x |
    >| Camera5 | C100_xxxxxx | 192.168.1.x |

1. Accédez à Home Assistant à travers un navigateur web avec le lien suivant http://ip_controleur:8123
1. Connectez-vous à home-assistant avec l'utilisateur administrateur reçu par mail


    > | login      | HAadmin                |
    > |------------|------------------------|
    > | password   | fournit dans l'email   |
1. Entrer dans le menu file editor, modifiez les adresses ip du contrôleur dans le fichier frigate.yaml
   1. ![image](https://user-images.githubusercontent.com/56079286/178120112-8e2fbbef-568d-4149-985b-d0860a9c8406.png){: height="36px" width="36px"}
   1. 

``` js
mqtt:
  host: 192.168.1.167
  port: 1883
  topic_prefix: frigate
  client_id: frigate
  user: mqtt
  password: *******

```

1. Entrer dans le menu file editor, modifiez les adresses ip des caméras dans le fichier frigate.yaml

``` js
cameras:
  Camera1:
    ffmpeg:
      inputs:
        - path: rtsp://********:********@192.168.1.193:554/stream1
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

Les caméras Tapo C100 se configurent à l'aide le l'application TP-Link Tapo disponible sur le [Play Store](https://www.frandroid.com/wp-content/plugins/humanoid-apps/url.php?app=1175231&store=google) et sur l'[App Store](https://www.frandroid.com/wp-content/plugins/humanoid-apps/url.php?app=1175231&store=ios). Il est nécessaire de créer un compte et de s'y connecter.

### Ajouter des caméras

1.  Alimenter la caméra
     >  **Réinitialisation** : Lorsque la caméra est sous tension,          appuyez sur le bouton Reset et maintenez-le enfoncé pendant au moins 5 secondes jusqu'à ce que la LED clignote en rouge. La caméra se réinitialise et redémarre. 
2.  Ouvrir l'application TP-Link Tapo 
3. Se connecter au Wi-Fi de la caméra
4.  Se connecter au Wi-Fi du site
5.  Entrer le nom de la caméra : camera#  
6.  Définir l’emplacement : Chambre
7.  Mise à jour firmware: 12:00 PM - 2:00PM

### Paramètres 

1.  Sélectionner camera# - Réglages - Paramètres caméra
    
1.  Caméra # - Version du firmware: Mettre à jour (~5 min)
    
    *  Mise à jour automatique: off    

1.  Fuseau horaire : UTC +1
    
1.  Inverser l’image: Off
    
1.  Etat de la LED : Off
    
1.  Alertes & détection
    
    *  Détection de mouvement : On
    
    *  AI Detection: Off
    
    *  Notifications d’activité: Off
    
    *  Notifications : Off
    
    *  Alarme de la caméra: Off

1.  Qualité vidéo : 360p (Paramètre plus disponible)
    
1.  Réglages avancés

    *  Mode Confidentiel: Off
    
    *  Correction de la distorsion: Off
    
    *  Enregistrement audio: off
    
    *  Fréquence CPL: Auto
    
    *  User: Morpheus - MP: 10 caractères
   
        *  [https://www.motdepasse.xyz/](https://www.motdepasse.xyz/), /!\ pas de caractère spéciaux, Upper-Lower-Number
    

    *  Paramètre d’affichage à l’écran
    
        *  Afficher l’horodatage: Off (no internet acces, no time server)
    
        *  Afficher le texte: On - Camera # (pas d’accent)
    
        *  Afficher le logo : Off
    
    *  Diagnostiques: Off
    
1.  Redémarrage automatique : Off (No time server)
    
1.  Redémarrer la caméra (~1 min)


## Configuration du contrôleur
- changer l'adresse IP du contrôleur dans le module MQTT
- Mise à jour IP des caméras sur frigate
- Redémarrage



## Configuration de l’interface home assistant



# Finalisation de la configuration réseau
## Blocage de l’accès internet des caméras
Le système installé sur les caméras communique avec les serveurs de TAPO pour permettre l’accès à distance. Les images étant envoyées sur des serveurs distants contrôlés par TAPO, il est nécessaire d’isoler les caméras en leur coupant tout accès à internet pour assurer la protection de la vie privée. Bien qu’un “reverse engineering” du firmware des caméras soit possible afin d’éviter l’envoi des données, cette méthode n’étant pas légale, il a été décidé de bloquer simplement l’accès pour éviter l’envoi de données. Différentes solutions permettent selon votre infrastructure informatique de réaliser cette opération, le choix vous revient.

# Fixation des caméras
Doivent être placée au dessus du lit, orientée vers la chambre pour faciliter l'exclusion de la zone du lit
# Test de la solution
