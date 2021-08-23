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