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
