# Situation 1
## Collecte des symptômes
### Premier outil

La première chose à faire est vérifier si le poste du directeur est capable de communique avec le serveur web, nous allons donc essayer de ping "www.formation.lab" et de faire  un dig "www.formation.lab" pour vérifier que l'addresse renvoyée est bien celle du serveur wwww .  

test du ping sur "www.formation.lab"  

![image](https://github.com/He202120/Admin-1/assets/92528729/00fc32b2-c06f-4223-bb11-323bbed0e267)  

test du dig sur "www.formation.lab" pour vérifier si l'ip renvoyée correspond au serveur www  

![image](https://github.com/He202120/Admin-1/assets/92528729/85b561fe-08ff-45ce-a7ab-4ab2e6573744)

### Deuxieme outil

Maintenant que nous savons que le client peut communiquer avec le serveur www testons l'affichage d'une page html stocker sur le serveur www via la commande "links http://www.formation.lab". Nous pouvons aussi lancer une analyse wireshark entre le switch et le serveur www .  

test avec links du poste client vers "http://www.formation.lab"

![image](https://github.com/He202120/Admin-1/assets/92528729/21ae23ec-6c6a-4c49-8afb-f40f38f2d11d)

trace wireshark entre le switch et le serveur www après l'utilisation de la commande links  

![image](https://github.com/He202120/Admin-1/assets/92528729/cbf1cfad-3952-4b55-acbc-39f36e491408)  

On voit bien qu'après l'utilisation de la commande links aucune page n'est trouvé et une erreur "Connexion refused" apparaît, ce qui nous est confirmé dans la trace wireshark avec l'addresse du directeur (ip=192.168.0.16) qui essaye de joindre le serveur www (ip=192.168.0.4) si on analyse plus précisement une trame que le serveur www renvoie au directeur voir ci-dessous, on peut observer que le serveur www renvoie toujours les flags (RST, ACK). ACK signifie que le que le serveur a bien reçu les demandes du directeur mais envoie ensuite un flag RST ce qui signifie que la connexion est interrompue.  

![image](https://github.com/He202120/Admin-1/assets/92528729/64a57f68-f886-4000-936b-05600f8ac139)

### Troisieme outil

Une chose important est de vérifier les ports qui sont a l'écoutent sur le serveur web. Nous pouvons observer que dans la trace ci-dessus que le port utilisé par le serveur www (par apache) est le port 80 pourtant lorsque nous faisons un netstat -nltpu sur le serveur www nous pouvons voir que le processus d'apache écoute sur le 8080.  

![image](https://github.com/He202120/Admin-1/assets/92528729/74bd545e-84e4-4e14-b5f5-9ca76bdc34fa)

Nous avons vu au cours qu'il existe un fichier venant de la configuration d'apache permettant de modifier les ports d'écoute. Ce fichier s'appelle ports.conf et ce bien là dedans que le serveur ecoute sur le porte 80. Donc le problème
vient de ça.  

![image](https://github.com/He202120/Admin-1/assets/92528729/bab4a5ba-761d-4657-9a6b-dd641d79c52e)  

## Description du problème















