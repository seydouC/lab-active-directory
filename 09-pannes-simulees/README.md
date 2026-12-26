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
