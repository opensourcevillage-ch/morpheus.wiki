À l’attention des installateurs du kit
# Contact
| **Courriel centralisé** | morpheus.veilles@gmail.com  |
|-------------------------|-----------------------------|
| Marius Weiler           | +41 79 751 84 52            |
| Guillaume Dubuis        | +41 78 889 51 03            |

## Schéma de principe du kit
![image](https://user-images.githubusercontent.com/56079286/178107200-4ff1c25f-2f32-4782-ad9e-1a4424475dc3.png)

# Installation du kit
## Étapes
1. Branchements et adresses IP
2. Configuration de home assistant
3. Reconfigurer le MQTT
4. Configuration des caméras
5. Finalisation de la configuration réseau
6. Fixation des caméras
7. Modifier les zones de détection
8. Test de la solution


## Branchements et adresses IP
1. Alimentez le contrôleur, les caméras ainsi que le chromecast avec leurs alimentations respectives.
    > Le controleur doit être branché électriquement sur la smartplug pour qu'elle puisse couper l'alimentation pour un redémarage à distance si besoin
2. Raccordez le contrôleur au réseau avec un câble Ethernet.
    > Le contrôleur et les caméras obtiennent des adresses IP par le DHCP (le SSID et mot de passe de votre WIFI a été configuré avant l'envoi du kit).
1. Sur le DHCP, fixez les adresses IP (réservations) du contrôlleur, des caméras, ainsi que du chromecast
1. Repérez et listez les adresses IP du contrôleur et les caméras dans le DHCP

    >| Matériel | Hostname | @ip |
    >|-|-|-|
    >| Controleur | homeassistant | 192.168.1.x |
    >| ChromeCast | Chromecast | 192.168.1.x |
    >| Camera1 | C100_xxxxxx | 192.168.1.x |
    >| Camera2 | C100_xxxxxx | 192.168.1.x |
    >| Camera3 | C100_xxxxxx | 192.168.1.x |
    >| Camera4 | C100_xxxxxx | 192.168.1.x |
    >| Camera5 | C100_xxxxxx | 192.168.1.x |
    
## Configuration de home assistant

1. Accédez à Home Assistant à travers un navigateur web avec le lien suivant http://ip_controleur:8123 (si vous ne conaissez pas l'adresse ip à remplacer (ip_controleur) vous pouvez essayer l'adresse suivante : http://homeassistant.local:8123 qui devrait répondre via la résolution DNS)
2. Connectez-vous à home-assistant avec l'utilisateur administrateur reçu par mail

3. Entrez dans le menu file editor et modifiez le fichier frigate.yml
    > Vous pouvez trouver le fichier frigate.yml en cliquant sur le dossier en haut à gauche\
    > <img src="https://user-images.githubusercontent.com/22891174/178143419-8e24c13b-4cfa-46c6-bf6a-97c57e8f660b.png"  width=60% 
       height=60%>

4. Modifiez l'adresse "host" et remplacez par l'adresse de votre controleur **(l'adresse 192.168.1.102 sert d'exemple, remplacez par l'adresse IP de votre contrôleur)**
``` python
mqtt:
  host: 192.168.1.102 
```


5. Modifiez les adresses ip des caméras dans le fichier frigate.yaml (les caractères *** représentes le nom d'utilisateur et mot de passe déjà pré-configuré pour vous, il suffit de remplacer 192.168.1.103 par l'adresse IP de votre première caméra, puis de faire la même chose plus bas pour les suivantes. Il ne faut rien changer d'autre --> il doit y avoir @ avant l'adresse IP (sans espace) puis l'adresse IP puis  :554/stream1 (sans espace entre deux)

``` python
cameras:
  Camera1:
    ffmpeg:
      inputs:
        - path: rtsp://*******:******@192.168.1.103:554/stream1
          roles:
            - detect
    detect:
      width: 640
      height: 360
      fps: 3
```
6. Sauvegardez le fichiers  <img src="https://user-images.githubusercontent.com/56079286/184421608-a276cca9-29cd-42d5-a508-e42d0d01eedf.png"  width=5% height=5%>

7. Redémarrez le contrôleur
    > Paramètres (au fond de la barre de défilement des menus) --> Système (descendre la bar de défilement) --> Redémarrer en haut à droite
    > ![Screenshot 2022-09-21 at 19 11 16](https://user-images.githubusercontent.com/22891174/191568565-81e7d47c-0cc7-4842-bcbd-44fa21bacebb.png)


## Reconfigurer le MQTT
![Screenshot 2022-09-21 at 18 32 05](https://user-images.githubusercontent.com/22891174/191563422-54747de2-5d94-471b-ae24-1b44a0b27337.png)

Afin de faire fonctionner le module MQTT qui transmets les alertes de Frigate à HomeAssistant, il est nécessaire de le reconfigurer.

Pour ce faire, cliquer sur Paramètres, puis cliquer sur Appareils et services
![Screenshot 2022-09-21 at 18 28 47](https://user-images.githubusercontent.com/22891174/191563112-6cdc29c0-955a-4faf-ba7e-ff2baf693639.png)

Ensuite, cliquer sur Configurer, dans le module Mosquitto broker
![Screenshot 2022-09-21 at 18 32 05](https://user-images.githubusercontent.com/22891174/191563525-a2949f02-2a74-480e-b0e4-e084c2551a35.png)

Cliquer ensuite sur RE-CONFIGURE MQTT en dessous de MQTT settings
![Screenshot 2022-09-21 at 18 47 36](https://user-images.githubusercontent.com/22891174/191564112-8d7de46f-dda5-482b-acd0-804cfa57f9c5.png)

Vous pouvez ensuite entrer le nom d'utilisateur et mot de passe MQTT transmis dans le fichier de mot de passe (si une erreur apparaît au premier clic sur suivant, réessayer) : 
![Screenshot 2022-09-21 at 18 49 46](https://user-images.githubusercontent.com/22891174/191564985-e2ac562e-cc75-4e0d-ad48-2ec1fc4c7fde.png)

Cette page s'affiche, ne changez pas les paramètres, défiler la page et cliquer sur soumettre : 
![Screenshot 2022-09-21 at 18 51 32](https://user-images.githubusercontent.com/22891174/191565361-e45f9b6d-c195-460d-bfae-ce7dbb02b7cf.png)

Un message de succès s'affiche, le MQTT a été reconfiguré avec succès

## Configuration des caméras
Les caméras envoyées dans le kit sont déjà configurées.

> Si besoin elles peuvent être reconfigurées par vos soins. 
> [Cliquez-ici](https://github.com/opensourcevillage-ch/morpheus/wiki/Configuration-des-cam%C3%A9ras-Tapo-C100) pour voir comment procéder.

## Finalisation de la configuration réseau
### Blocage de l’accès internet des caméras
Le système installé sur les caméras communique avec les serveurs de TAPO pour permettre l’accès à distance. Les images étant envoyées sur des serveurs distants contrôlés par TAPO, il est nécessaire d’isoler les caméras en leur coupant tout accès à internet pour assurer la protection de la vie privée. Différentes solutions permettent selon votre infrastructure informatique de réaliser cette opération.

## Fixation des caméras
Avant de fixer les caméras, il est nécessaire de tester la solution. Alimentez toutes les caméras et assurez vous de voir les alertes dans home assistant.

### Mise en place d'une prise avec bouton on / off
Afin que les familles et les soignants puissent couper l'alimentation électrique de la caméra, l'installation d'une prise on/off est nécessaire. L'interrupteur peut être placé sur la table de nuit.
Exemple de modèles utilisés : 

1. [ Cliquez-ici pour suivre le lien sur le site d'Obi](https://www.obi.ch/fr/barres-multiprises/bloc-multiprises-safety-line-avec-interrupteur-noir-5-prises-2-m/p/1282235)

    > <img src="https://user-images.githubusercontent.com/22891174/178144304-bd3c1418-d656-4432-a845-1533f6a3e4e3.png"  width=60% height=60%>


2. [ Cliquez-ici pour suivre le lien sur le site my-store](https://www.my-store.ch/fr/multimedia/steffen/cables-deconomie-denergie/steffen-cable-deconomie-denergie-mouse-td-3x1mm2-2m-avec-interrupteur-a-bascule/p/19221273?utm_source=google&utm_medium=cpc&gclid=Cj0KCQjw8amWBhCYARIsADqZJoV9QBOEhKt2h00OCKMjDYAdrsr0su2ErXBCTdlhcqNlmxdRZ7VaXQQaAgVAEALw_wcB)

    > <img src="https://user-images.githubusercontent.com/22891174/178145428-f09a24bd-2753-4be7-a418-e05bbbc05932.png"  width=60% height=60%>

### Fixation au mur 

1. Fixez les caméras aux murs à l'aide des visses et gabarits de montage.
2. Raccordez les caméras avec leurs alimentations à la multiprise munie de l'interrupteur
   > Les caméras sont fournies préconfigurées. Dès l'allumage, la connexion au WiFi est automatique. Les adresses IP sont fournies par le DHCP. 

   > Les LED des caméras ont été désactivées. Elles n'indiquent pas l'état de fonctionnement.

### Positionnement dans la chambre
Les caméras doivent être placées au dessus du lit, orientée vers la chambre pour faciliter l'exclusion de la zone du lit. Cela permet d'éviter des détection de la personne dans son lit. Si la caméra était placée de l'autre côté de la chambre, la zone d'exclusion pourrait couper la zone de détection d'une personne entre la caméra et le lit.

> L'exemple de placement, ci-dessous, permet de repérer une silhouette dans toute la chambre, tout en apercevant une partie du lit pour vérifier la présence du patient <img src="https://user-images.githubusercontent.com/22891174/178144104-8a81cd2a-3075-42c8-ad3a-6ef14e38a972.png"  width=60% height=60%>
## Modification de la durée des alarmes
La durée pendant laquelle la caméra est affichée lors d'une alarme peut être réglée sur le panneau Admin. Pour l'ouvrir cliquez sur Overview, puis choisissez l'onglet Admin. La durée en minute peut être modifiée sur cette page.

## Modification des zones de détection
1. Dans le menu gauche cliquez sur Settings puis Add-ons puis Frigate. Enfin cliquez sur **Open Web UI** (voir capture ci-dessous)
    > <img src="https://user-images.githubusercontent.com/22891174/178161638-cbd4894d-e19f-4377-aa8a-5ed61e148323.png"  width=60% 
       height=60%>
    > 
    > Ne cochez pas "show in side bar", cela permettrait à l'utilisateur veilles d'accéder à Frigate et de voir les caméras même lorsqu'aucune alerte n'est levée.
2. Cliquez la caméra sur laquelle vous voulez régler les zones
3. En haut à droite de l'image, cliquez sur Debug (voir capture d'écran ci-dessous)
    > <img src="https://user-images.githubusercontent.com/22891174/178149326-7cb43f97-7393-4dc2-a724-7b9c2bf84149.png"  width=60% 
       height=60%>
4. En dessous de l'image, cliquez sur "show options" puis "mask & Zone creator"
5. A droite de "Motion Mask" cliquez sur "add" et cliquez dans les 4 coins de la zone du lit 
    > <img src="https://user-images.githubusercontent.com/22891174/178149387-8355bc9c-741c-4595-bb68-a85e941fa1c8.png"  width=60% height=60%>
    > 
    > Il faut régler la zone proche du bord par lequel le patient se lève afin d'assurer une bonne détection lorsque le patient est au bord du lit.
6. Après avoir terminé le rectangle du lit, cliquer sur "copy" (à gauche du bouton "add")
7. Il faut maintenant coller dans le fichier de configuration de la caméra : Menu de gauche / File Editor puis coller après la caméra, au même niveau que detect comme ci-dessous :
``` python
  Camera1:
    ffmpeg:
      inputs:
        - path: rtsp://*******:*******@192.168.1.193:554/stream1
          roles:
            - detect
    detect:
      width: 640
      height: 360
      fps: 3
    motion:
      mask:    
        - 338,233,32,233,0,360,411,360
```

# Modifier la durée de l'alarme, l'heure de début et de fin
La caméra du patient en alarme s'affiche sur la page de l'utilisateur veille pendant une durée déterminée. Le règlage a été configuré sur 6 minutes mais peut être modifié. Les alarmes ne s'affichent que de 19h (7PM) à 7h du matin (7AM), ceci peut également être modifié.
Il faut être connecté avec le compte administrateur pour pouvoir modifier ce règlage :
Menu de gauche : Aperçu
Puis dans l'onglet admin s'affiche comme sur la capture ci-dessous :

> <img src="https://user-images.githubusercontent.com/22891174/182945628-92aa0c41-c217-4128-bc86-f5b9609c021c.png"  width=60% height=60%>

# Mise en place du Chromecast
Pour installer le chromecast, qui a déjà été configuré pour se connecter à votre WIFI, il suffit de le brancher électriquement, puis de le raccorder à un écran (non fourni dans le kit) en le branchant dans le port HDMI de l'écran.


# Recevoir les notifications sur un appareil mobile (téléphone IOS Android ou tablette)
Afin de recevoir les notifications, il suffit de télécharger l'application HomeAssistant (disponible sur l'apple store et l'android store), de connecter l'appareil au WIFI puis de configurer l'application (entrer l'adresse du contrôleur, se connecter avec l'utilisateur veille (voir liste des mots de passe envoyée par mail).

