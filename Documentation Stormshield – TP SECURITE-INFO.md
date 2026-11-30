# Documentation Stormshield – TP SECURITE-INFO

Nov 30, 2026 · @turbo

## Vue d'ensemble

Le Stormshield relie trois zones (Internet, ADMIN, DMZ) et décide, règle par règle, ce qui a le droit de passer. Les règles sont lues de haut en bas : la première qui correspond au paquet s'applique, les suivantes sont ignorées.

```
                 Internet
                    |
               [ out ]  (réseau SIO)
                    |
  VLAN100-ADMIN --[ in ]  STORMSHIELD  [ dmz1 ]-- VLAN70-DMZ
  192.168.100.0/24      192.168.100.254   192.168.70.254   192.168.70.0/24
  CLIENT-ALPINE .10                                         SRV-WEB (ex. .10)
  PC-prestataire .50
```

| Zone | Interface du Stormshield | Segment VMware | IP du pare-feu | Objets créés automatiquement |
| --- | --- | --- | --- | --- |
| Internet | out | SIO | déjà configurée | Firewall\_out, Firewall\_out\_address |
| ADMIN | in | VLAN100-ADMIN | 192.168.100.254/24 | Firewall\_in, Network\_in |
| DMZ | dmz1 | VLAN70-DMZ | 192.168.70.254/24 | Firewall\_dmz1, Network\_dmz1 |

Les noms in / out / dmz1 sont les noms par défaut : vérifie les tiens dans Configuration > Réseau > Interfaces. L'IP de SRV-WEB n'est pas donnée dans le sujet : 192.168.70.10 sert d'exemple dans ce document.

## Objet physique ou objet réseau ?

Un objet physique est une vraie carte réseau (une interface) ; un objet réseau est une étiquette logicielle (une machine, un réseau, un groupe…) qu'on réutilise dans les règles.

- **Objet physique** : l'interface (out, in, dmz1). Elle se configure dans Configuration > Réseau > Interfaces. On ne la crée pas, on la paramètre (zone, IP, masque).
- **Objet réseau** : se crée dans Configuration > Objets > Objets réseau. Les règles de filtrage et de NAT utilisent ces objets, jamais directement une IP tapée à la main.
- Les objets liés à une interface (Firewall\_in, Network\_in…) sont des objets réseau, créés automatiquement à partir de l'interface physique.

Les noms de menus peuvent varier un peu selon la version du firmware (SNS 4.x supposé).

| Élément du TP | Type | Où le créer |
| --- | --- | --- |
| out, in, dmz1 | Objet physique (interface) | Configuration > Réseau > Interfaces |
| Firewall\_in, Firewall\_dmz1, Firewall\_out | Objet réseau (machine = le pare-feu lui-même, auto) | Automatique |
| Network\_in, Network\_dmz1 | Objet réseau (réseau, auto) | Automatique |
| Internet | Objet réseau prédéfini (tout sauf les réseaux privés) | Déjà présent |
| Any | Objet réseau prédéfini (n'importe quelle adresse) | Déjà présent |
| client-alpine (192.168.100.10) | Objet réseau de type Machine | Objets réseau > Ajouter > Machine |
| pc-prestataire (192.168.100.50) | Objet réseau de type Machine | Objets réseau > Ajouter > Machine |
| srv-web (192.168.70.10) | Objet réseau de type Machine | Objets réseau > Ajouter > Machine |
| pays-interdits (Russie, Iran, Corée du Nord) | Objet réseau de type Groupe de régions | Objets réseau > Ajouter |
| http, https, ssh, rdp, ntp, dns | Objet de type Service (port + protocole) | Déjà présents (voir annexe du sujet) |
| heures-autorisees | Objet temps (pas un objet réseau) | Configuration > Objets > Objets temps |
| sites-prestataire | Objet Web (groupe d'URL) | Configuration > Objets > Objets Web |

## Étape 1a : configurer l'interface DMZ (objet physique)

L'interface DMZ est un objet physique : on lui donne une IP et une zone pour que le pare-feu devienne la passerelle de la DMZ.

1. Sur CLIENT-ALPINE, mets l'IP 192.168.100.10/24, passerelle 192.168.100.254.
2. Ouvre https://192.168.100.254 et connecte-toi avec admin.
3. Va dans Configuration > Réseau > Interfaces et double-clique sur l'interface DMZ (dmz1).
4. Onglet Configuration générale : mets-la en **Interface protégée** (réseau interne, donc filtrée).
5. Onglet Configuration de l'interface > Plan d'adressage : choisis **Statique**, puis ajoute l'adresse **192.168.70.254** avec le masque **255.255.255.0**.
6. Clique sur Appliquer.

| Champ | Valeur | Type |
| --- | --- | --- |
| Interface | dmz1 | Objet physique |
| Mode | Interface protégée | Paramètre de l'interface |
| Adresse IP | 192.168.70.254 | Paramètre de l'interface |
| Masque | 255.255.255.0 | Paramètre de l'interface |
| Objets créés en retour | Firewall\_dmz1, Network\_dmz1 | Objets réseau (automatiques) |

SRV-WEB doit utiliser 192.168.70.254 comme passerelle, sinon il ne pourra pas répondre au-delà de la DMZ.

## Étape 1b : créer les objets réseau

Il faut trois objets de type Machine avant d'écrire les règles. Chemin : Configuration > Objets > Objets réseau > Ajouter > Machine.

| Nom de l'objet | Type | Adresse IPv4 | Sert à |
| --- | --- | --- | --- |
| client-alpine | Machine | 192.168.100.10 | L'administrateur, seul autorisé en SSH et RDP vers la DMZ |
| srv-web | Machine | 192.168.70.10 (exemple) | Le serveur web de la DMZ |
| pc-prestataire | Machine | 192.168.100.50 | Le poste du prestataire (étape 2) |

Objets déjà disponibles, à ne pas recréer : Network\_in (réseau ADMIN), Network\_dmz1 (réseau DMZ), Internet, Any, Firewall\_out.

Pour NTP, tu peux aussi créer un groupe **reseaux-internes** (type Groupe) contenant Network\_in et Network\_dmz1, ce qui évite d'écrire deux règles.

## Étape 1c : NAT sortant (accès Internet)

Les adresses 192.168.x.x sont privées : pour sortir sur Internet, le pare-feu les remplace par sa propre adresse côté out (c'est le « masquerading »).

Chemin : Configuration > Politique de sécurité > Filtrage et NAT, choisir la politique **securite-info** (ancien Filter\_7), onglet **NAT**. Il faut deux règles, une par zone.

| N° | Source d'origine | Destination d'origine | Interface de sortie | Source traduite | Type |
| --- | --- | --- | --- | --- | --- |
| 1 | Network\_in | Any | out | Firewall\_out | Source : objet réseau. Interface : objet physique |
| 2 | Network\_dmz1 | Any | out | Firewall\_out | Source : objet réseau. Interface : objet physique |

Pour renommer la politique : dans la liste déroulante, choisir Filter\_7, puis Éditer > Renommer en securite-info.

Le NAT ne laisse rien passer à lui seul : sans règle de filtrage correspondante, le trafic est quand même bloqué.

## Étape 1d : règles de filtrage (politique securite-info)

Chemin : Filtrage et NAT, onglet **Filtrage**. Une règle = qui (source) parle à qui (destination) sur quel service, avec quelle action. Tout est interdit par défaut : on n'ajoute que ce qui est demandé.

Le vocabulaire : « sortant » = du réseau interne vers Internet, « entrant » = d'Internet vers l'interne, « inter-zones » = entre ADMIN et DMZ.

| N° | Sens | Source | Destination | Service | Action | Demande du sujet |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Toutes interfaces | Any | Any | ICMP : echo request (ping) | Passer | Ping autorisé partout |
| 2 | Inter-zones | client-alpine | Network\_dmz1 | ssh, rdp | Passer | Admin seul en SSH et RDP vers la DMZ |
| 3 | Inter-zones | Network\_in | srv-web | http, https | Passer | ADMIN navigue sur le site de la DMZ |
| 4 | Sortant | Network\_in | Internet | http, https | Passer | ADMIN navigue sur Internet |
| 5 | Sortant | Network\_dmz1 | Internet | http, https | Passer | DMZ a accès à Internet |
| 6 | Sortant | reseaux-internes (Network\_in + Network\_dmz1) | Internet | dns | Passer | Nécessaire pour résoudre les noms (non cité dans le sujet) |
| 7 | Sortant | reseaux-internes | Internet | ntp | Passer | Synchronisation NTP pour toutes les machines |
| 8 | Entrant | Any | srv-web | http | Passer | Publication du site (NAT entrant, voir 1e) |
| 9 | Tous | Any | Any | Any | Bloquer | Règle finale la plus restrictive |

À retenir pour la restriction maximale :

- Choisis des **services précis** (http, https, ssh…) et jamais « Any ».
- La source est une **machine** quand la demande vise une personne (client-alpine), un **réseau** quand elle vise un groupe (Network\_in).
- Ne supprime pas la règle d'accès à l'interface d'administration déjà présente (accès https du réseau in vers le pare-feu), sinon tu perds l'accès web au Stormshield.

Types utilisés dans ces règles : Source et Destination sont des objets réseau ; les services sont des objets de type Service ; les interfaces physiques n'apparaissent pas dans les colonnes Source/Destination (elles servent dans le NAT et dans l'interface d'entrée).

## Étape 1e : NAT entrant (publier le site web)

Le NAT entrant redirige une connexion venue d'Internet vers le serveur de la DMZ. L'utilisateur extérieur vise l'adresse du pare-feu côté out, et le Stormshield transmet à srv-web.

Chemin : Filtrage et NAT > onglet **NAT** > règle de redirection.

| Champ | Valeur | Type |
| --- | --- | --- |
| Interface d'entrée | out | Objet physique |
| Source d'origine | Any | Objet réseau |
| Destination d'origine | Firewall\_out (adresse du pare-feu côté out) | Objet réseau |
| Service d'origine | http | Service |
| Destination traduite | srv-web | Objet réseau |
| Service traduit | http | Service |

Ensuite, la règle de filtrage n°8 du tableau précédent autorise le trafic : source Any, destination **srv-web**, service http, action Passer. Dans le filtrage, on écrit l'adresse réelle du serveur (après traduction), pas celle du pare-feu.

Pour tester depuis l'extérieur, utilise l'adresse IP du Stormshield sur le réseau SIO dans un navigateur.

## Étape 2 : politique securite-plus (Filter\_8)

On renomme Filter\_8 en **securite-plus** et on y reprend seulement le NAT sortant du VLAN100-ADMIN (règle 1 de l'étape 1c) et les règles d'accès Internet de l'ADMIN. La DMZ et la publication du site ne sont pas reprises.

### Objets à créer

| Objet | Type | Contenu | Où |
| --- | --- | --- | --- |
| heures-autorisees | Objet temps | Lundi à vendredi, 06:00 à 22:00 | Configuration > Objets > Objets temps |
| pays-interdits | Objet réseau, groupe de régions | Russie, Iran, Corée du Nord | Objets réseau > Ajouter |
| sites-prestataire | Objet Web, groupe d'URL | www.stormshield.com, www.cyber.gouv.fr et leurs sous-domaines (joker `*`) | Configuration > Objets > Objets Web |
| pc-prestataire | Objet réseau, Machine | 192.168.100.50 | Déjà créé en 1b |

Vérifie aussi que le fuseau horaire et l'heure du Stormshield sont corrects (Configuration > Système > Configuration générale), sinon la plage horaire sera décalée. Pour les sous-domaines, la formulation du sujet est ambiguë : demande à l'enseignant s'il attend aussi stormshield.com sans le www.

### Filtrage URL et SSL (sans déchiffrement)

Le filtrage URL regarde l'adresse demandée en HTTP ; le filtrage SSL regarde le nom du site dans la connexion HTTPS sans la déchiffrer. Il faut donc un profil de chaque type pour le prestataire.

| Profil | Menu | Règle 1 | Règle par défaut |
| --- | --- | --- | --- |
| URL prestataire (un emplacement libre, ex. URL\_01) | Configuration > Protection applicative > Filtrage d'URL | Passer : groupe sites-prestataire | Bloquer |
| SSL prestataire (ex. SSL\_01) | Configuration > Protection applicative > Filtrage SSL | Passer sans déchiffrer : nom de domaine (CN) des deux sites et sous-domaines | Bloquer sans déchiffrer |

### Règles de filtrage de securite-plus

L'ordre compte : le blocage géographique passe en premier, puis le prestataire (plus précis), puis le reste de l'ADMIN.

| N° | Source | Destination | Service | Action | Horaire | Profils URL / SSL |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Network\_in | pays-interdits | Any | Bloquer | Toujours | Aucun |
| 2 | pc-prestataire | Internet | http, https, dns | Passer | heures-autorisees | URL prestataire / SSL prestataire |
| 3 | Network\_in | Internet | http, https, dns | Passer | heures-autorisees | Profils par défaut (tout passe) |
| 4 | Any | Any | ICMP echo request | Passer | Toujours | Aucun (si on garde le ping) |
| 5 | Any | Any | Any | Bloquer | Toujours | Aucun |

La règle 3 s'applique à client-alpine car le prestataire est déjà pris par la règle 2 (première règle qui correspond). Hors des heures autorisées (nuit et week-end), aucune règle de passage ne correspond : la règle 5 bloque.

## Tests de vérification et export

Chaque test confirme une règle précise ; teste aussi les cas interdits, ils doivent échouer.

| Test | Depuis | Commande | Résultat attendu |
| --- | --- | --- | --- |
| Ping de la passerelle DMZ | CLIENT-ALPINE | `ping 192.168.70.254` | Réponse |
| Site de la DMZ | CLIENT-ALPINE | `wget -qO- http://192.168.70.10` | Page web |
| SSH vers la DMZ | CLIENT-ALPINE | `ssh etudiant@192.168.70.10` | Connexion |
| SSH vers la DMZ (cas interdit) | Une autre IP de l'ADMIN | `ssh etudiant@192.168.70.10` | Bloqué |
| Internet | CLIENT-ALPINE ou SRV-WEB | `wget -qO- http://example.com` | Page reçue |
| Site depuis l'extérieur | Machine du réseau SIO | Navigateur sur l'IP out du Stormshield | Page web |
| Pays interdits | CLIENT-ALPINE | Impossible à tester facilement : vérifie le journal | Règle 1 visible dans les logs |
| Prestataire, site autorisé | CLIENT-ALPINE avec IP 192.168.100.50 | `wget -qO- https://www.stormshield.com` | Page reçue |
| Prestataire, autre site | Idem | `wget -qO- https://www.example.com` | Bloqué |

Pour voir quelle règle a laissé passer ou bloqué un paquet : Journaux > Trafic réseau (la colonne Règle donne le numéro).

### Export à rendre

Configuration > Système > Maintenance > Sauvegarder. Enregistre le fichier **nom.na** (avec ton nom) et dépose-le pour l'enseignant sur le réseau.

## Erreurs fréquentes et mémo

Les pièges les plus courants viennent de l'ordre des règles et de l'oubli du DNS.

- **Ordre des règles** : une règle trop large placée en haut masque celles du dessous. Va du plus précis au plus général, avec « Bloquer tout » en dernier.
- **DNS oublié** : sans la règle dns, la navigation échoue alors que http et https sont autorisés.
- **NAT sans filtrage** : le NAT traduit les adresses, le filtrage autorise. Il faut les deux.
- **Passerelle** : SRV-WEB et CLIENT-ALPINE doivent avoir comme passerelle l'IP du Stormshield de leur zone.
- **Applique la politique** : après modification, clique sur Appliquer, et vérifie que la politique active est la bonne (securite-info ou securite-plus).
- **Interface physique ou objet réseau** : l'interface se configure dans Réseau > Interfaces ; tout ce qui est utilisé dans une règle est un objet réseau.

| Je veux… | Je fais… | Type d'élément |
| --- | --- | --- |
| Donner une IP à une zone | Configurer l'interface | Objet physique |
| Désigner un poste ou un serveur | Créer une Machine | Objet réseau |
| Désigner une zone entière | Utiliser Network\_in, Network\_dmz1 | Objet réseau |
| Sortir sur Internet avec une IP privée | Règle NAT sortant | Règle NAT (interface out + Firewall\_out) |
| Publier un serveur | Règle NAT entrant + règle de filtrage | Règle NAT + règle de filtrage |
| Limiter à certaines heures | Objet temps dans la règle | Objet temps |
| Bloquer des pays | Groupe de régions en destination | Objet réseau |
| Limiter les sites web | Profils URL et SSL | Objets Web et profils de protection |
