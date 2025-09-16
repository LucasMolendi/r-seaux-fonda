sommaire :
- <span style="color:coral">I. Les bases des réseaux</span>
- <span style="color: coral">II. L'adressage IP </span>
- <span style="color: coral">III. Le routage</span>
	- <span style="color:green">Routage <b>RIP</b></span>
	- <span style="color: green"><b>Routage Statique</b></span>
- <span style="color: coral">IV. Trunk et STP(Spanning Tree Protocol)</span>



# <span style ="color: coral">I. Les bases des réseaux :</span>

Un réseau informatique est une infrastructure qui connecte des nœuds – ordinateurs, serveurs, routeurs ou périphériques – pour permettre l’échange d’informations et le partage de ressources. Ces connexions peuvent être établies via des supports physiques (comme des câbles Ethernet ou la fibre optique) ou des technologies sans fil (Wi-Fi, Bluetooth). Les réseaux sont essentiels pour répondre à divers besoins : partager des données, permettre une communication en temps réel, accéder à des services distants, ou encore interconnecter des infrastructures complexes.

Les réseaux adoptent différentes **topologies**, chacune ayant des avantages spécifiques selon l’usage :

- **Bus** : simple et économique, où tous les dispositifs partagent un seul canal de communication.
- **Étoile** : couramment utilisée dans les environnements modernes, cette structure centralisée offre une gestion et une fiabilité accrues.
- **Arbre** : combinaison d’étoiles, idéale pour les grands réseaux hiérarchisés.

Pour assurer leur fonctionnement, les réseaux s'appuient sur des équipements comme les **switchs** (qui redirigent les données de manière intelligente), les **routeurs** (qui gèrent les connexions entre différents réseaux) et les **hubs** (qui diffusent les données à tous les appareils connectés). Des protocoles tels que ceux définis par le modèle OSI garantissent également une communication fluide en standardisant les échanges entre appareils.

Aujourd’hui, les réseaux sont omniprésents. Dans les entreprises, ils permettent la gestion des applications, le partage des ressources et la communication avec le cloud. À domicile, ils connectent des appareils IoT pour automatiser les tâches quotidiennes. Dans les centres de données et les infrastructures de télécommunication, ils supportent des services critiques comme les jeux en ligne, la diffusion de contenu ou les systèmes financiers. En somme, les réseaux sont le fondement de notre monde interconnecté, transformant la manière dont les individus et les organisations communiquent et collaborent.

# <span style="color: coral">II. L'adressage IP :</span>

L'adressage IPv4 est crucial pour l’identification des appareils sur un réseau et leur communication. Une adresse IPv4 est composée de 32 bits, généralement représentée par quatre octets séparés par des points, comme `192.168.1.1`. Cette structure permet de diviser l'adresse en deux parties : la portion réseau et la portion hôte. Le **masque de sous-réseau** définit la taille du réseau et du sous-réseau, en précisant le nombre de bits réservés pour chaque portion.

Les adresses IPv4 sont organisées en **classes**, adaptées à différents types de réseaux :

- **Classe A** : pour de grands réseaux (ex. `10.0.0.0`).
- **Classe B** : pour des réseaux de taille moyenne (ex. `172.16.0.0`).
- **Classe C** : pour les petits réseaux, souvent utilisés dans les environnements domestiques ou petites entreprises (ex. `192.168.0.0`).

Les adresses **privées** (par exemple `192.168.0.0` à `192.168.255.255`) sont utilisées dans les réseaux internes et ne sont pas directement accessibles sur Internet, tandis que les adresses **publiques** sont uniques et utilisées pour la communication sur Internet.

Le **masque de sous-réseau** comme `255.255.255.0` (ou `/24` en notation CIDR) détermine combien de bits sont réservés à l’identification du réseau et combien peuvent être utilisés pour les hôtes. Cette configuration permet de diviser un grand réseau en sous-réseaux plus petits, optimisant ainsi l’utilisation des adresses et la gestion du réseau.

Sur des équipements Cisco, la configuration des adresses IPv4 se fait via le CLI avec des commandes simples pour attribuer une adresse IP à une interface et configurer les routes par défaut. Par exemple :

```bash
Router(config)# interface GigabitEthernet 0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
```

Cette commande assigne une adresse à l'interface du routeur et active l'interface pour qu'elle puisse communiquer avec les autres appareils du réseau.

En résumé, l’adressage IPv4, bien qu’étant limité par le nombre d'adresses disponibles, reste la norme principale pour les réseaux, avec des mécanismes comme le **DHCP** pour l’attribution automatique d’adresses et le **NAT** pour permettre l'accès aux réseaux privés depuis Internet.

# <span style="color: coral">III. Le routage :</span>

Le routage est essentiel pour acheminer les paquets de données à travers un réseau. Il existe plusieurs méthodes pour déterminer le chemin que doivent emprunter ces paquets, et deux des plus courantes sont le **routage statique** et le **routage dynamique avec RIP** (Routing Information Protocol). Chacune de ces méthodes présente des avantages et des inconvénients selon le type de réseau et les exigences en matière de gestion des routes.

## <span style ="color: green">Routage <b>RIP (Routing Information Protocol)</b></span>

RIP est un protocole de routage dynamique qui permet aux routeurs d'échanger des informations sur les chemins disponibles dans le réseau. Il utilise le nombre de **sauts** comme métrique pour déterminer le meilleur chemin. RIP est particulièrement adapté aux réseaux plus petits ou à ceux qui n'exigent pas des mises à jour très rapides des tables de routage.

**Caractéristiques** :

- Limité à un maximum de **15 sauts**, ce qui restreint son utilisation dans les réseaux plus grands.
- Mise à jour des tables de routage toutes les **30 secondes**, ce qui peut induire une latence dans les changements de topologie.
- RIP utilise l'algorithme de **Bellman-Ford** pour calculer les chemins.

**Exemple de configuration RIP sur Cisco** :

```bash
Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# network 192.168.1.0
Router(config-router)# network 10.0.0.0
Router(config-router)# no auto-summary
Router# show ip route
```

Cette configuration active RIP version 2, annonce les réseaux `192.168.1.0` et `10.0.0.0`, et désactive le résumé automatique des sous-réseaux.

## <span style="color: green"><b>Routage Statique</b></span>

Le **routage statique** est une méthode dans laquelle l’administrateur configure manuellement les routes que les routeurs doivent suivre. Contrairement au routage dynamique, le routage statique ne s’adapte pas automatiquement aux changements du réseau et nécessite une gestion manuelle de toutes les routes.

**Caractéristiques** :

- Il est plus stable et sécurisé, car les routes sont fixes et ne changent pas à moins qu’elles ne soient modifiées manuellement.
- Il ne nécessite pas de bande passante pour les mises à jour, contrairement à RIP qui échange des informations de routage toutes les 30 secondes.
- Idéal pour les réseaux simples ou les environnements où un contrôle précis est nécessaire sur le chemin des données.

**Exemple de configuration de routage statique sur Cisco** :

```bash
Router(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.1
```

Cette commande configure une **route par défaut** qui permet d'acheminer tous les paquets destinés à un réseau inconnu vers l'adresse IP `192.168.1.1`. Pour un réseau spécifique, voici un autre exemple :

```bash
Router(config)# ip route 192.168.2.0 255.255.255.0 192.168.1.2
```

Cela envoie le trafic destiné au réseau `192.168.2.0/24` vers le routeur `192.168.1.2`.

## <span style="color: green">Comparaison entre <b>RIP</b> et <b>Routage Statique</b></span>

- **RIP** est un protocole dynamique, simple à configurer, et convient aux réseaux de taille moyenne où la topologie peut changer fréquemment. Toutefois, sa métrique (le nombre de sauts) le rend moins précis pour les réseaux plus complexes.
- **Le routage statique**, bien qu'il nécessite une gestion manuelle, offre un contrôle total sur les chemins empruntés par les données. Il est plus sécurisé et stable, mais moins flexible en cas de changement de topologie ou d'ajout de nouveaux réseaux.

# <span style="color:coral">IV. Trunk et STP (Spanning Tree Protocol)</span>

## <span style="color: green">1. Trunking :</span>

Le **trunking** est une méthode utilisée pour transmettre plusieurs VLANs (Virtual LANs) sur un seul lien physique entre des équipements réseau, comme des switches ou des routeurs. Cela permet de maximiser l'utilisation de l'infrastructure réseau et de réduire le nombre de câbles nécessaires pour interconnecter les appareils. Le trunking fonctionne en taguant les trames avec des informations sur le VLAN auquel elles appartiennent, ce qui permet à un seul lien physique de transporter des données pour plusieurs VLANs simultanément.

- **Caractéristiques** :
    - Utilisé pour relier des switches entre eux ou entre un switch et un routeur.
    - Permet de gérer plusieurs VLANs via une seule connexion physique.
    - Utilise le **protocole IEEE 802.1Q** pour insérer des tags VLAN dans les trames Ethernet.

**Exemple de configuration du trunking sur Cisco** :

```bash
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk encapsulation dot1q
```

Cette configuration définit le port `GigabitEthernet 0/1` comme un port trunk et lui attribue l'encapsulation `dot1q` pour le passage des VLANs.

## <span style="color:green">2.<b> Spanning Tree Protocol (STP)</b> :</span>

Le **Spanning Tree Protocol** (STP), défini par la norme IEEE 802.1D, est utilisé pour prévenir les boucles de commutation dans un réseau local (LAN). Dans un réseau avec plusieurs switches, les boucles peuvent provoquer des collisions de données et une saturation du réseau. STP assure qu'il existe un seul chemin actif entre chaque paire de switches, en désactivant les chemins redondants qui pourraient former des boucles. Si un chemin principal échoue, STP réactive automatiquement un chemin redondant pour maintenir la communication.

- **Fonctionnement de STP** :
    - Un switch est élu comme **Root Bridge**, celui avec le plus bas identifiant.
    - Les autres switches déterminent les **Root Ports** (le port vers lequel il faut envoyer les paquets pour atteindre le Root Bridge) et les **Designated Ports** (les ports à utiliser pour transmettre des données).
    - Les autres ports sont placés en état **Blocking**, afin d'éviter la formation de boucles.

**Exemple de configuration STP sur Cisco** :

```bash
Switch(config)# spanning-tree vlan 1 root primary
Switch(config)# spanning-tree vlan 1 priority 24576
```

Cette configuration définit le switch actuel comme le Root Bridge pour le VLAN 1 et ajuste sa priorité pour qu’il soit élu Root. Le paramètre `priority` peut être ajusté pour influencer le processus d’élection du Root Bridge.

## <span style="color: green">3. <b>STP</b> : États des ports :</span>

Les ports STP peuvent se trouver dans différents **états** :

- **Blocking** : Le port ne transmet pas de données pour éviter les boucles.
- **Listening** : Le port est en attente d'informations pour s'assurer qu'il n'y a pas de boucle avant de commencer à apprendre les adresses MAC.
- **Learning** : Le port commence à apprendre les adresses MAC.
- **Forwarding** : Le port transmet activement des données.
- **Disabled** : Le port est administrativement désactivé.

Le processus de STP garantit qu'un réseau avec plusieurs chemins entre les switches ne provoque pas de boucles en plaçant certains ports en état **Blocking** ou **Listening**, tout en assurant que les chemins principaux restent ouverts pour le trafic.

## <span style="color:green">4. Configurations communes sur Cisco Packet Tracer :</span>

Voici quelques configurations courantes sur Cisco Packet Tracer pour le trunking et STP :

- **Configurer un port en mode trunk** :

```bash
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk encapsulation dot1q
```

- **Vérifier le statut de STP et les ports** :

```bash
Switch# show spanning-tree
```

- **Voir les VLANs configurés et leurs ports associés** :

```bash
Switch# show vlan brief
```

Ces commandes permettent de configurer les ports trunk et de vérifier l'état de STP et des VLANs sur un switch Cisco, assurant ainsi une gestion efficace du réseau local et de la connectivité inter-VLAN.