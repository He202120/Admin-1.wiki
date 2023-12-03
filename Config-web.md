## Configuration de apache
## Modifier le fichier /etc/apache2/apache2.conf par ceci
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
