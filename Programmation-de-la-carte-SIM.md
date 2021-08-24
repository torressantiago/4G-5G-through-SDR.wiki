# Programmation de la carte SIM
→ Etre sur un PC windows (windows 7 dans notre cas).

→ Installer le driver fourni dans l’archive  (GemPcCCID). (Le driver peut être trouvé sur le site de Gemalto au lien suivant : https://supportportal.gemalto.com/csm/?id=kb_article_view&sys_kb_id=07c49457db258b08d298728dae9619e0&sysparm_article=KB0016515 )

→ Lancer le logiciel de programmation des cartes SIM fourni dans l’archive (GRSIMWrite 3.10).
![](https://i.imgur.com/tSJMlmw.png)

→ Ouvrir le capot du lecteur de carte sim à l’aide du côté pointu d’un bouchon de stylo.

→ Inserer la carte SIM.

→ Sélectionner GEMALTO USB KEY SMART CARD READER 1 dans le menu déroulant (en haut à gauche), cliquer sur refresh si il n’apparaît pas.

→ Cliquer sur « READ CARD » pour lire la carte.

→ Modifier les données souhaités, les données importantes sont entourées en rouge sur l’image.

→ Le bouton « Same with LTE » permet repercuter les changements effectués à droite (la partie LTE) vers la gauche (la partie GSM).

→ Pour OAI il faut faire attention à ce que l’algorithme soit bien Milenage

# Configuration d'un APN
Un APN est nécessaire pour permettre à l'UE d'accéder à Internet. Ceci est créé depuis l'UE, puis une modification est apportée au fichier de configuration du EPC pour refléter cela.

Depuis l'UE, accédez aux paramètres réseau de la carte SIM utilisée. À partir de là, un APN peut être ajouté, généralement sous « Noms des points d'accès » . Créez un nouvel APN avec le nom et l'APN « test123 », comme illustré dans la figure suivante.
![](https://docs.srsran.com/en/latest/_images/apn_ue.jpg)

L'APN choisi doit correspondre avec ce qui à été enregistré dans l'EPC.