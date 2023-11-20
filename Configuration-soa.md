### fichier named.conf dans le résolveur

`options {`
        `directory "/var/cache/bind";`

        `allow-recursion {`
                `192.168.0.0/24;`
                `127.0.0.1/32;`
        `};`

        `listen-on { any; };`
        `listen-on-v6 { none; };`

        `pid-file "/var/run/named/named.pid";`
        `allow-transfer { none; };`

        `dnssec-validation no; `
        `dnssec-enable no;`

`};`

`zone "." IN {`
        `type hint;`
        `file "/usr/share/dns/root.hints";`
`};`

`zone "localhost" IN {`
        `type master;`
        `file "db.local";`
        `allow-update { none; };`
        `notify no;`
`};`

`zone "127.in-addr.arpa" IN {`
        `type master;`
        `file "db.127";`
        `allow-update { none; };`
        `notify no;`
`};`

`zone "woodytoys.lab" IN {`
    `type forward;`
    `forwarders { 192.168.0.2; };`
    `forward only;`
`};`

`logging {`
        `channel "misc" {`
            `file "/var/log/named/misc.log" versions 4 size 4m;`
            `print-time YES;`
            `print-severity YES;`
            `print-category YES;`
        `};`
        `channel "query" {`
            `file "/var/log/named/query.log" versions 4 size 4m;`
            `print-time YES;`
            `print-severity NO;`
            `print-category NO;`
        `};`
        `category default {`
            `"misc";`
        `};`
        `category queries {`
            `"query";`
        `};`
`};`


### fichier named.conf dans le soa
`options {
        directory "/var/cache/bind";

        allow-recursion {none;};
    
    recursion no;

    allow-query {
        192.168.0.0/24;
    };

        listen-on { any; };
        listen-on-v6 { none; };

        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };

};

zone "." IN {
        type hint;
        file "/usr/share/dns/root.hints";
};

zone "localhost" IN {
        type master;
        file "db.local";
        allow-update { none; };
        notify no;
};

zone "woodytoys.lab" IN {
    type master;
    file "/etc/bind/woodytoys.lab.zone";
};

zone "127.in-addr.arpa" IN {
        type master;
        file "db.127";
        allow-update { none; };
        notify no;
};

logging {
        channel "misc" {
            file "/var/log/named/misc.log" versions 4 size 4m;
            print-time YES;
            print-severity YES;
            print-category YES;
        };
        channel "query" {
            file "/var/log/named/query.log" versions 4 size 4m;
            print-time YES;
            print-severity NO;
            print-category NO;
        };
        category default {
            "misc";
        };
        category queries {
            "query";
        };
};

### fichier woodytoys.lab.zone pour le soa
`$TTL 86400
@   IN  SOA soa.woodytoys.lab. admin.woodytoys.lab. (
               2023112001 ; Serial
               3600       ; Refresh
               1800       ; Retry
               604800     ; Expire
               86400 )    ; Minimum TTL

; Name Servers
woodytoys.lab.  IN  NS  soa.woodytoys.lab.

; Machines
soa             IN  A   192.168.0.2
resolv          IN  A   192.168.0.1
dhcp            IN  A   192.168.0.3
www             IN  A   192.168.0.4
mail            IN  A   192.168.0.5`

### Utilisez les commandes suivantes pour vérifier la validité des configurations sur le soa
`named-checkconf /etc/bind/votre/named.conf
named-checkzone woodytoys.lab /etc/bind/woodytoys.lab.zone`

### Pour démarrer le soa
`named -c /etc/bind/named.conf -g &`

### Pour tester aller sur le resolveur et faire 
`dig soa woodytoys.lab [ip du soa]`