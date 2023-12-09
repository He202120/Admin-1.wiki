# Situation 1
## Collecte des symptômes
### Premier outil
Je vais d'abord effectuer un ip addr sur le poste du client pour bien vérifier que celui-ci possède une addresse ip  

![image](https://github.com/He202120/Admin-1/assets/92528729/efe7b64e-eddb-4102-a1ab-25145e3da99c)  
  
Il en possède bien une donc le dhcp n'est pas la cause du problème.

### Second outil

En premier je vais tester la connexion du client en faisant un ping sur le poste du client d'abord sur 8.8.8.8 (addr de google) et ensuite sur "www.google.com".  
  
Pour le 8.8.8.8:  
![image](https://github.com/He202120/Admin-1/assets/92528729/f600fa65-7aed-4369-9faf-a40ac4baa436)  
Pour le "www.google.com":  
![image](https://github.com/He202120/Admin-1/assets/92528729/f59fd2b8-42a4-4424-96ab-027f62404d20)  
  
J'en deduis que le problème vient probablement du DNS étant donné que la résolution du nom de domaine n'est pas passée.
