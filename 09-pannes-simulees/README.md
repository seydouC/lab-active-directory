# Étape 9 : Pannes simulées

Objectif : provoquer des pannes courantes en entreprise, puis les diagnostiquer et les réparer avec la même méthode : symptôme, tests, cause, réparation, vérification.

## Panne 1 : plus aucun serveur DHCP

### Contexte
Le DHCP est en basculement entre SRV-AD-01 et SRV-AD-02. Avec SRV-AD-01 éteint, SRV-AD-02 prend le relais et le client garde l'adresse 192.168.10.150.

![Basculement DHCP](panne-dhcp-1-basculement.png)

J'ai ensuite arrêté le service DHCP sur SRV-AD-02 : plus aucun serveur ne distribue d'adresses.

### Symptôme
L'utilisateur ne peut plus ouvrir le dossier partagé.

![Partage inaccessible](panne-dhcp-2-partage-inaccessible.png)

### Diagnostic
- `ipconfig /renew` : impossible de contacter le serveur DHCP.
- `ipconfig /all` : adresse APIPA 169.254.254.103.
- `ping 192.168.10.101` : échec, car le client n'est plus dans le réseau 192.168.10.0/24 et n'a pas de passerelle.
- `Get-Service DHCPServer` sur SRV-AD-02 : service arrêté.

![Adresse APIPA](panne-dhcp-3-adresse-apipa.png)

### Cause
Le service DHCP était arrêté sur SRV-AD-02, alors que SRV-AD-01 était éteint.

### Réparation
Sur SRV-AD-02 : `Start-Service DHCPServer`

Sur le client : `ipconfig /renew`

### Vérification
Le client récupère l'adresse 192.168.10.150, le ping répond et le dossier partagé s'ouvre.

![Partage accessible](panne-dhcp-4-partage-accessible.png)

### Ce que j'ai appris
Une adresse 169.254.x.x montre que le poste n'a reçu aucune réponse DHCP. Il faut ensuite trouver pourquoi : câble, VLAN ou serveur. Savoir si un seul poste ou tous les postes sont touchés oriente la recherche.


## Panne 2 : le basculement DHCP ne revient pas

Cette panne n'était pas prévue : elle est apparue après la panne 1, quand j'ai rallumé SRV-AD-01.

### Symptôme
Les deux serveurs sont allumés, mais le basculement reste à l'état `CommunicationInterrupted` sur SRV-AD-02.

![Basculement interrompu](panne-basculement-1-interrompu.png)

### Diagnostic
- Service DHCP sur SRV-AD-01 : démarré.
- Ping entre les deux serveurs : réussi.
- `Get-NetConnectionProfile` sur SRV-AD-01 : réseau non identifié, profil `Public`.
- `Get-DhcpServerv4Failover` sur SRV-AD-01 : état bloqué sur `Startup`.
- `netstat -ano | findstr ":647"` sur SRV-AD-01 : aucune connexion avec le partenaire.

![Profil Public et état Startup](panne-basculement-2-profil-public.png)

### Cause probable
SRV-AD-01 utilisait uniquement son propre DNS, qui n'est pas encore prêt au démarrage. Il n'a pas reconnu le réseau du domaine et son service DHCP est resté bloqué au démarrage du basculement.

### Réparation
Sur SRV-AD-01 :
1. `Restart-NetAdapter -Name "Ethernet"` : le profil passe à `DomainAuthenticated`.
2. `Restart-Service DHCPServer` : la connexion avec SRV-AD-02 sur le port 647 est rétablie et l'état redevient `Normal`.

![Connexion rétablie sur le port 647](panne-basculement-3-connexion-retablie.png)

### Prévention
SRV-AD-01 interroge maintenant SRV-AD-02 en premier, puis lui-même :

`Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.101,127.0.0.1`

### Vérification
Après un redémarrage de SRV-AD-01, sans aucune autre action, le profil est `DomainAuthenticated` et le basculement est à l'état `Normal`.

![État après redémarrage](panne-basculement-4-apres-redemarrage.png)

### Ce que j'ai appris
Un service démarré et un ping réussi ne prouvent pas que tout fonctionne : il faut vérifier l'état du service lui-même. Un contrôleur de domaine ne doit pas dépendre uniquement de son propre DNS au démarrage.
