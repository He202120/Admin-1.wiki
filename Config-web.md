## Configuration de apache
## Modifier le fichier /etc/apache2/apache2.conf par ceci
Le serveur écoute sur les ports 80 et 8080
```
Listen 80
ServerName www.woodytoys.lab

IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

ErrorLog /var/log/apache2/error.log
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
CustomLog /var/log/apache2/access.log combined
LogLevel debug
```
## Quelques fichiers important
/var/www/html/ : contient les pages du site par défaut  
/var/www/cgi-bin/ : contient les scripts cgi  
/var/www/error/ : contient les pages affichées en cas d’erreur — et d’autres répertoires à découvrir par vous-même.  
## Pour verifier la config apache
```apache2ctl -S```  
## Fichier de la page active par défaut
On trouvera le fichier qui est appeler par defaut dans `/etc/apache2/sites-enabled` mais en réalité le fichier n'est pas vraiment là dedans il a un lien dans un autre fichier pour voir ce lien on fait `ls -lath`.  
Il existe en réalité deux fichiers pour stocker les sites l'un stock les sites actif et l'autre les sites disponnible
## Gestion des erreurs
On va retrouver les erreurs dans `/var/log/apache2`
### Pour le fichier access.log
Il va stocker toutes les connections qu'il y a eut avec le site. Exemple d'une connection :  
``192.168.0.34 - - [03/Dec/2023:11:27:26 +0000] "GET / HTTP/1.1" 200 3477 "-" "Links (2.20.2; Linux 5.4.0-148-generic x86_64; GNU C 9.2.1; text)"
``  
192.168.0.34 - correspond à la machine qui fait la requête  
GET - protocol pour recevoir la page  
200 - code voulant dire que la page repond correctement 
## Pour push un fichier de available à enable il faut faire cette commande 
`a2ensite [nom du fichier ce trouvant dans sites-available exemple : www-woodytoys-lab.conf`
## Pour enlever un fichier se trouvant dans sites-enabled
`a2dissite [nom du fichier que l'on veut enlever]` 
## Fichier de configuration en fonction des demandes
* Faire en sorte que si aucun fichier n'est spécifié dans l'URL, le serveur renvoie le fichier index.html par défaut.  Cela permettra au client d'obtenir une page web lorsqu'il navigue directement sur http://www.woodytoys.lab.   (astuce : Si la directive est refusée, vous devrez problement charger le module dir : "a2enmod dir").  
* Modifier le répertoire de stockage des documents web ("DocumentRoot") pour que le nouveau répertoire soit /home/user/html.  Pour tester : N'oubliez pas de créer le répertoire en question et d'y ajouter un fichier html! 
* Spécifiez une adresse email pour l’administrateur (par ex. la vôtre)
* Indiquer que les fichiers envoyés par défaut pour chaque répertoire sont les fichiers test.html au lieu de index.html
* Le serveur ne doit accepter de requêtes que de la part du directeur
```# Fichier principal de configuration d'Apache2

# Global configuration
ServerName www.woodytoys.lab
ServerAdmin martin@gmail.com

DocumentRoot /var/www/html/ #permet d'enlever /index.html dans links http://www.woodytoys.lab/index.html

<Directory />
    Options FollowSymLinks
    AllowOverride None
</Directory>

<Directory /home/user/html>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require ip adresseIPDuDirecteur
    DirectoryIndex test.html
    Require all granted
</Directory>

Listen 80
Listen 8080

# Configurations additionnelles pour les virtual hosts, si nécessaire
# IncludeOptional sites-enabled/*.conf
```
## Pour lancer la config
```apache2ctl start```
# Question dans le tp 
## Dans quel fichier est défini le port sur lequel Apache doit écouter? 
Le fichier se trouve dans /etc/apache2/ports.conf
## Comment savoir quels modules sont activés?  
Le fichier se trouve dans /etc/apache2/mods-enabled
## Qui est l'utilisateur unix utilisé par Apache, et à quel endroit est-il configuré? 
Le fichier se trouve dans /etc/apache2/envvars et les lignes ressembles à cela  
```
export APACHE_RUN_USER=www-data 
export APACHE_RUN_GROUP=www-data
```
## A quel endroit spécifie-t'on le port à utiliser en cas d'activation de SSL? 
Le fichier se trouve dans /etc/apache2/ports.conf et ressemble à cela  
```
<IfModule ssl_module>
	Listen 443
</IfModule>
```
