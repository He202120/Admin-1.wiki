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

Parfait nous voyons donc que le résolveur le problème ne vient pas du résolveur mais de la connexion entre le client et le résolveur sachant que l'ip qui  a été attribué au client est via le dhcp nous allons voir si le dhcp précise bien au client l'ip du DNS. ( avoir "option domain-name-servers [ip du resolver]).








