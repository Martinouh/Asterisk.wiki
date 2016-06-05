#  VoIP
## Intervenants d'une communication de type VoIP:
### Protocole SIP:
> _Session Initiation Protocol (SIP) est un protocole standard ouvert de gestion de sessions souvent utilisé dans les télécommunications multimédia (son, image, etc.) Il est depuis 2007 le plus courant pour la téléphonie par internet (la VoIP)._
_SIP n'est pas seulement destiné à la VoIP mais aussi à de nombreuses autres applications telles que la visiophonie, la messagerie instantanée, la réalité virtuelle ou même les jeux vidéo en ligne_.

SIP partage de nombreuses similitudes avec le protocole HTTP comme le codage en ASCII et les codes de réponse.
Le client envoie des requêtes au serveur, qui lui renvoie une réponse. 

Ses **méthodes principales**:
                            
                            1.INVITE permet à un client de demander une nouvelle session,
     
                            2.ACK confirme l'établissement de la session,

                            3.CANCEL annule un INVITE en suspens,

                            4.BYE termine une session en cours,

                            5.OPTIONS permet de récupérer les capacités de gestion des usagers, sans ouvrir de session,

                            6.REGISTER permet de s'enregistrer auprès d'un serveur d'enregistrement.


**Composants:**

-Les **User Agents** sont les agents que l'on retrouve dans les téléphones SIP, les softphones (logiciels de téléphonie sur IP) des ordinateurs et PDA ou les passerelles SIP.

-Le **Registrar** est un serveur qui gère les requêtes REGISTER envoyées par les Users Agents pour signaler leur emplacement courant. Ces requêtes contiennent donc une adresse IP, associée à une URI, qui seront stockées dans une base de données.
Les URI SIPs sont très similaires dans leur forme à des adresses email : sip:utilisateur@domaine.com
Généralement, des mécanismes d'authentification permettent d'éviter que quiconque puisse s'enregistrer avec n'importe quelle URI.Un Proxy SIP sert d'intermédiaire entre deux User Agents qui ne connaissent pas leurs emplacements respectifs (adresse IP). En effet, l'association URI / Adresse IP a été stockée préalablement dans une base de données par un Registrar. Le Proxy peut donc interroger cette base de données pour diriger les messages vers le destinataire.

-Un **Proxy SIP** sert d'intermédiaire entre deux User Agents qui ne connaissent pas leurs emplacements respectifs (adresse IP). En effet, l'association URI / Adresse IP a été stockée préalablement dans une base de données par un Registrar. Le Proxy peut donc interroger cette base de données pour diriger les messages vers le destinataire.

### IPBX 
> _Dans l'industrie des télécommunications, on désigne par PABX IP (PBX IP ou encore IPBX) un autocommutateur téléphonique privé utilisant le protocole internet (IP) pour gérer les appels téléphoniques d'une entreprise, en interne sur son réseau local (LAN). Couplé à des technologies de voix sur IP, les communications téléphoniques pourront être acheminées sur le réseau étendu (WAN) de l'entreprise._

## Déploiement de notre système:

### IPBX Astérisk

**Configuration:**

1) **sip.conf**, utilisé pour la configuration global du serveur ainsi que l'ajout d'utilisateurs. Ce fichier se trouve à l'adresse /etc/asterisk/sip.conf.

_Architecture d'ajout de user:_![](http://i.imgur.com/JhY9zoL.png?1)
_Users dans SIP.conf:_![](http://i.imgur.com/VgHHDp2.png?1)

2) **extensions.conf**, plan de numérotation utilisé pour configurer quoi faire en fonction d'une action. Ce fichier se trouve à l'adresse /etc/asterisk/extensions.conf. 

_Principe: exten => extension,priorité,action._
![](http://i.imgur.com/vVVtGon.png?1)

3) **voicemail.conf**, utilisé pour configurer la messagerie vocale. Ce fichier se trouve à l'adresse /etc/asterisk/voicemail.conf.
![](http://i.imgur.com/XMrtp6i.png?1)

4) Plus éventuellement d'autres fichiers intéressants tels que **features.conf** qui permet par exemple de configurer un parking d'appel. 

Pour se connecter en mode client au serveur: commande **rasterisk**. Une fois connecté on peut voir des informations liées au serveur telles que la liste des users avec **sip show users**. Il est également important de faire un **reload** en CLI après chaques modifications d'un ficher de configuration pour que celle-ci soit prise en compte.

**Le softphone**

X-LITE,car son interface est très intuitive et permet son utilisation en toute simplicité. De plus il propose gratuitement des services tels qu'un chat, différents modes,...

                                              Enregistrer son compte avec X-LITE:
![Enregistrer compte](http://i.imgur.com/ImkkNq2.png)

                                              Enregistrement auprès du registrar
![](http://i.imgur.com/bz2v7iR.png)

_Capture SIP d'une communication:_
![](http://i.imgur.com/4EU3BtQ.png?1)

 


