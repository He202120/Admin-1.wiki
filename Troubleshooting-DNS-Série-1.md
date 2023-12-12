# Situation 1
## Collecte des symptômes
### Premier outil
Je vais d'abord effectuer un ip addr sur le poste du client pour bien vérifier que celui-ci possède une addresse ip  

![image](https://github.com/He202120/Admin-1/assets/92528729/efe7b64e-eddb-4102-a1ab-25145e3da99c)  
  
Il en possède bien une donc cela n'est pas la cause du problème.

### Second outil

En premier je vais tester la connexion du client en faisant un ping sur le poste du client d'abord sur 8.8.8.8 (addr de google) et ensuite sur "www.google.com" pour tester si la résolution du nom de domaine du resolveur fonctionne.  
  
Pour le 8.8.8.8:  
![image](https://github.com/He202120/Admin-1/assets/92528729/f600fa65-7aed-4369-9faf-a40ac4baa436)  
Pour le "www.google.com":  
![image](https://github.com/He202120/Admin-1/assets/92528729/f59fd2b8-42a4-4424-96ab-027f62404d20)  
  
J'en deduis que le problème vient probablement du DNS étant donné que la résolution du nom de domaine n'est pas passée. Je me dirige donc sur le serveur du resolver et je fais là aussi un ping pour voir si celui-ci à accès à internet voila ce que cela donne.  
  
Pour le 8.8.8.8:  

![image](https://github.com/He202120/Admin-1/assets/92528729/6f28a8e3-ff42-4403-b6e9-61cc1b7659eb)  
Pour le "www.google.com":  
 
![image](https://github.com/He202120/Admin-1/assets/92528729/927a8416-44c1-4baf-9742-1d9dce2b1932)   

Maitenant que nous pensons que le problème vient que le client ne sait pas communiquer avec le resolver lançons une trace wireshark entre le switch et le resolver pour voir si lorsque le client dig sur "www.google.com" ou ping "www.google.com" la requête est bien envoyé au resolveur. Testons cela.  
 
![image](https://github.com/He202120/Admin-1/assets/92528729/00e0cef5-310d-460f-a76f-13b66f2aef58)  

Nous pouvons tester maintenant de faire la même chose mais en précisant l'ip du résolveur lors du dig ("dig @192.168.0.1 www.google.com")

![image](https://github.com/He202120/Admin-1/assets/92528729/b09397a7-5c51-4ecb-94f0-3b3271e4be2a)  

## Description du problème

Parfait nous voyons donc que le problème ne vient pas du résolveur étant donné que dans notre analyse nous voyons bien que le résolveur parvient à faire la résolution de nom de domaine lorsque l'on précise l'ip du résolveur au client. Le problème vient donc de la connexion entre le client et le résolveur sachant que l'ip qui a été attribué au client par le dhcp nous allons voir la configuration du DHCP.  

![image](https://github.com/He202120/Admin-1/assets/92528729/231e353b-9b5a-4729-a976-773e1cebbba7)  

## Résolution du problème

On peut voir qu'il manque l'option "option domain-name-servers [ip du resolver];)" à la config nous allons donc le rajouter pour voir si cela fonctionne.  

![image](https://github.com/He202120/Admin-1/assets/92528729/c918a71d-2697-47c4-a663-49e162bbfc99)  

Nous lançons le DHCP à l'aide de la commande dhcpd -cf /etc/dhcp/dhcpd.conf et faisons un ps -A pour vérifier que le processus du DHCP tourne bien  

![image](https://github.com/He202120/Admin-1/assets/92528729/721991a1-c87a-47fb-9aca-d9d56bdc10c4)

Nous allons donc maintenant tester notre solution en retournant sur le client pour tester un ping vers "www.google.com"  

![image](https://github.com/He202120/Admin-1/assets/92528729/f16e8b53-ff4c-43d2-88a5-7dfe4f897f27)

Le problème a bien été réglé pour être sûr nous pouvons aussi tester avec un dig sur www.google.com ainsi qu'une analyse wireshark entre le switch et le resolveur.   

![image](https://github.com/He202120/Admin-1/assets/92528729/9f45e1d8-f60b-450a-b231-879d2d0ff61e)

Nous confirmons donc que le problème a été résolu et nous pouvons voir dans la trace wireshark que le client parvient bien à communiquer avec le DNS.

# Situation 2 
## Collecte des symptômes
### Premier outil

Tout d'abord, nous avons fait un ping vers "www.google.com" sur le poste du client et voyons que ça marche sans problème.  

![image](https://github.com/He202120/Admin-1/assets/92528729/d74b6b81-5409-4d7e-b7bc-3b9100224236)  

Nous allons donc essayer de ping "www.formation.lab" et nous voyons que cela ne marche pas et qu'il n'y a aucune requête DNS qui s'affiche sur la capture wireshark entre le switch et le SOA. Mais nous pouvons voir que les requêtes arrivent bien au resolver car les logs du résolveur renvoient des informations sur "www.formation.lab.  

![image](https://github.com/He202120/Admin-1/assets/92528729/51a2c757-c68e-4c0f-b7fa-080e3b3ce5ea)  

Comme pour la situation 1 nous allons maitenant faire un dig vers "www.formation.lab" mais en précisant l'ip du SOA sachant que nous sommes dans les mêmes condition que l'étape du dessus.  

![image](https://github.com/He202120/Admin-1/assets/92528729/f2beaa3f-4d22-4c22-b613-d034060b3abb)  
  
Nous voyons bien que le SOA parvient à nous renvoyer l'ip de "www.formation.lab"  

![image](https://github.com/He202120/Admin-1/assets/92528729/912cd2fd-692c-4959-9a85-386724e3197c)  

## Description du problème

Nous pouvons en déduire étant donné que le problème ne vient pas du SOA car il peut nous renvoyer l'ip de "www.formation.lab" lorsque nous précisons son ip lors du dig, nos soupçons se penchent donc sur le resolveur qui ne nous renvoit pas vers le SOA lors que nous lui demandons des informations sur la zone "formation.lab.". Nous allons donc analyser le fichier de configuration du resolveur.  

![image](https://github.com/He202120/Admin-1/assets/92528729/13d7fc5b-f6ab-4d81-92e6-4cf287caa8cd)

## Résolution du problème

Nous voyons que dans le fichier de configuration du resolveur qu'il y a aucune configuration pour la zone "formation.lab." ce qui explique que lorsque l'on dig "www.formation.lab" du client rien n'arrive car le resolveur doit normalement posséder une configuration pour la zone "formation.lab." de type forward ainsi que pour sa zone reverse "0.168.192.in-addr.arpa". Il faut indiquer au résolveur qu'il peut forwarder les requêtes concernant cette zone au serveur SOA, nous allons donc rajouter cela à la configuration.  

![image](https://github.com/He202120/Admin-1/assets/92528729/7398f397-694a-438e-9a9d-9ccb94ddd9eb)  

Nous pouvons donc maintenant relancer le resolveur et faire un ping et un dig sur "www.formation.lab" depuis le poste client tout en capturant une trace wireshark entre le switch et le SOA.  

![image](https://github.com/He202120/Admin-1/assets/92528729/b2bb5d82-12ce-4bbf-8a57-7016245f86aa)

Nous obsrvons sur la trace wireshark que lors du ping vers "www.formation.lab" le resolveur (source:192.168.0.1) nous renvoit bien vers le SOA (destination:192.168.0.2) et que la resolution du nom de domaine s'effectue. Pour ce qui est du dig nous observons que le resolveur nous renvoit l'ip de "www.formation.lab" comme étant "192.168.0.4".  

Nous pouvons aussi tester le reverse avec la commande dig -x [ip de www.formation.lab] et donne ceci.  

![image](https://github.com/He202120/Admin-1/assets/92528729/206675b6-9631-4812-87a8-be8edc21420d)

# Situation 3
## Collecte des symptômes
### Premier outil

Comme pour toutes les situations nous allons d'abord tester la resolution d'un nom de domaine du resolveur avec la commande ping "www.google.com".  

![image](https://github.com/He202120/Admin-1/assets/92528729/a178688c-fea4-44d9-b418-466b26ae1bfe)

Ensuite nous allons tester la connexion avec le SOA avec un ping sur "www.formation.lab" tout en capturant écoutant entre le switch et le resolveur pour  voir ce qui se passe. Nous allons aussi garder les log du serveur du resolveur pour voir ce qui s'y passe.  

![image](https://github.com/He202120/Admin-1/assets/92528729/27bd3575-10ed-4115-9285-8f83fc0c924c)

Comme nous pouvons voir sur les logs du resolveur nous avons des query failed mais penchons nous sur la trace wireshark qui est beaucoup plus explicite.
D'abord trouvons les différents acteurs de cette trames, l'ip 192.168.0.10 correspond à notre poste client, l'ip 192.168.0.1 correspond à notre serveur resolveur et l'ip 192.168.0.2 correspond à notre serveur SOA.  

Dans les 4 premiers packets nous pouvons voir différentes requêtes entre le poste client et le resolveur voir ci-dessous. Nous observons dans les 2 premiers packets que le client demande au serveur l'ip de "www.formation.lab" et que dans les 2 packets suivant le resolveur repond qu'il n'y a pas de nom de domaine correspond à "www.formation.lab" dans le SOA donc notre premier suspect est un problème dans le SOA.  

![image](https://github.com/He202120/Admin-1/assets/92528729/55bc06ac-841a-49ec-941f-9d0e7e0c6ba0)  

Nous allons ensuite analyser les requêtes entre le resolveur et le SOA en filtrant le flux UDP de la requete de type A du resolveur voir ci-dessous. Nous pouvons voir que dans la première trame le resolveur demande l'ip de "www.formation.formation.lab" au SOA, dans la deuxième trame nous pouvons voir la reponse du SOA au resolveur et nous pouvons voir un Server failure de type A pour "www.formation.formation.lab". Nous pouvons observer qu'il y a déjà un problème dans le nom de domaine "www.formation.formation.lab" alors que nous avons demandé pour "www.formation.lab".  

![image](https://github.com/He202120/Admin-1/assets/92528729/df99df92-1b06-473c-8026-90e614f0eb21)

## Description du problème

Au vu des erreurs que nous avons obtenu lors de l'analyse des packets envoyé au resolveur et ensuite au SOA après un ping sur "www.formation.lab" nous pouvons déduire que l'erreur provient du SOA comme spécifié par wireshark lors qu'il essaye d'obtenir l'ip de "www.formation.lab" au près du SOA. Pour résoudre ce problème dirigeons-nous vers le fichier de configuration du SOA.  

![image](https://github.com/He202120/Admin-1/assets/92528729/efe22dc5-bc35-4de6-8a42-87d2e84a40ca)

## Résolution du problème

D'abord analysons la configuration de la zone "formation.lab." dans le named.conf du SOA, le problème n'a pas l'air de venir de là paramètre renseignés sont correctes.  

![image](https://github.com/He202120/Admin-1/assets/92528729/cd1a0d38-77bd-4b21-8dbb-6b06bff9b7a0)

Rendons-nous maintenant de la fichier zone qui s'occupe de la zone "formation.lab.". Et là bingo nous pouvons voir dans le fichier le nom du serveur qui fait autorité (ligne : "@ IN SOA soa.formation.lab vvds.ephec.be." ) n'est pas un FQDN ainsi que pour le nom du serveur de nom qui s'occupe de la zone (ligne: "@ IN NS soa.formation.lab") les deux devraient être "soa.formation.lab." et non "soa.formation.lab". Changeons cela et testons la configuration  

![image](https://github.com/He202120/Admin-1/assets/92528729/b77e79b2-79a1-4495-8496-09245e8e5ad8)

Nous allons essayer de faire un ping du poste client vers "www.formation.lab" tout en utilisant wireshark entre le switch et le resolveur. Nous pouvons voir cette fois que le ping fonctionne et que les packets trames wireshark ne possèdent pas d'erreur. Et que lorsque le client (192.168.0.10) demande l'ip de "www.formation.lab" le resolveur (192.168.0.1) lui renvoie "192.168.0.4" ce correspond à l'ip du www configurer dans le fichier zone de formation.lab .

![image](https://github.com/He202120/Admin-1/assets/92528729/9d8cad71-7b5a-45f2-bd5e-8604f5bae746)  

Nous pouvons aussi vérifier si le reverse fonctionne depuis le poste client avec un nslookup [ip du serveur www.formation.lab] ou dig -x [ip du serveur www.formation.lab].  

![image](https://github.com/He202120/Admin-1/assets/92528729/eba44256-d24b-4ded-9d7b-3ec30e50955c)



























