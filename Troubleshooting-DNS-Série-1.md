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













