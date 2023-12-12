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

Une chose important est de vérifier les ports qui sont a l'écoutent sur le serveur web. Nous pouvons observer que dans la trace ci-dessus que le port utilisé par le serveur www (par apache) est le port 80 pourtant lorsque nous faisons un netstat -nltpu sur le serveur www nous pouvons voir que le processus d'apache écoute sur le 8080 (le problème peut venir de là).  

![image](https://github.com/He202120/Admin-1/assets/92528729/74bd545e-84e4-4e14-b5f5-9ca76bdc34fa)

Nous avons vu au cours qu'il existe un fichier venant de la configuration d'apache permettant de modifier les ports d'écoute. Ce fichier s'appelle ports.conf et ce bien là dedans que le serveur ecoute sur le porte 80. Donc le problème
vient de ça.  

![image](https://github.com/He202120/Admin-1/assets/92528729/bab4a5ba-761d-4657-9a6b-dd641d79c52e)  

## Description du problème

Comme nous venons de voir les ports sont très important dans la configuration de base étant donnée que links (sans précision sur un port) fonction normalement sur le port 80 (pour http) ce qui dans notre cas nous pose problème étant donné que le client ne précise pas le port sur le quel il veut que sa commande requête links fonction. Etant donné que le processus apache2 ecoute sur le 8080 techniquement si nous précisons le port dans la requête links cela devrait fonctionner testons cela.

## Proposition de solution

Voici le test avec la links sur le poste du directeur en précisant le port 8080  

![image](https://github.com/He202120/Admin-1/assets/92528729/0494bb87-a8f1-4656-a9e4-09f29c391f81)  

Et voici le résultat de cette requête  

![image](https://github.com/He202120/Admin-1/assets/92528729/b3d323e7-4d70-48bf-a8dd-a9116aba3602)  

Nous voyons donc que cela fonctionne et que pour rétablir le site accèssible directement avec "http://www.formation.lab" nous devons juste modifier le port dans le fichier de configuration du service apache2 (apache2.conf) pour le mettre à l'écoute sur le port 80. Testons cela.  

![image](https://github.com/He202120/Admin-1/assets/92528729/ea39bbe3-3a27-4f82-a53a-2f860234df59)  

Et voici le résultat de cette requête  

![image](https://github.com/He202120/Admin-1/assets/92528729/2a865ab0-1fd5-403d-a5db-a4ae740433e7)  

Petite capture wireshark entre le switch et le serveur www  

![image](https://github.com/He202120/Admin-1/assets/92528729/6819a21e-45d5-4d0d-98db-ec7424acac18)  

Nous voyons bien que l'html a été envoyé avec un code 200 qui signifie ok  

![image](https://github.com/He202120/Admin-1/assets/92528729/0f220732-8730-4fe0-b603-aa310fad7e18)

Le problème a donc été résolu.


















