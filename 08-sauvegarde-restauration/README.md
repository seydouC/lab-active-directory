## Étape 8 — Sauvegarde et restauration Active Directory

### Objectif
Sauvegarder l'état système d'un contrôleur de domaine, simuler une perte de 
données, puis restaurer en mode "faisant autorité" pour que la restauration 
s'impose face à la réplication.

### 1. Installation de l'outil de sauvegarde
```powershell
Install-WindowsFeature Windows-Server-Backup
Get-WindowsFeature Windows-Server-Backup
```
![Installation Windows Server Backup](01-installation-backup.png)

### 2. Préparation d'un disque dédié
Disque virtuel de 20 Go ajouté, initialisé, monté en `E:` :
```powershell
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E
```
![Disque initialisé](02-disque-initialise.png)

### 3. Sauvegarde de l'état système
Sauvegarde du System State vers E:.
![Sauvegarde réussie](03-sauvegarde-reussie.png)

### 4. Vérification
```powershell
wbadmin get versions
```
![Identifiant de version](04-wbadmin-versions.png)

### 5. Simulation de la perte et restauration
- Suppression du compte de test `test.restauration`
- Redémarrage en mode DSRM
- Restauration de la sauvegarde, puis restauration **faisant autorité** 
  (`ntdsutil` → `authoritative restore`)

### 6. Validation
```powershell
Get-ADUser test.restauration -Properties SID,ObjectGUID
```
Exécuté sur SRV-AD-01 et SRV-AD-02 : même SID et même ObjectGUID sur les deux → 
restauration propagée par réplication.

![SID/GUID sur SRV-AD-01](05-srv-ad-01-sid-guid.png)
![SID/GUID sur SRV-AD-02](06-srv-ad-02-sid-guid.png)

```powershell
Get-Service kdc
```
![KDC Running](07-kdc-running.png)

### Panne de réplication détectée et corrigée
En revérifiant l'état du lab après la restauration, la commande suivante sur 
SRV-AD-02 a révélé un problème de réplication :

```powershell
repadmin /showrepl
```

![Erreur de réplication DNS](08-replication-erreur.png)

```
Dernière erreur : 8524 (0x214c) : Échec de l'opération DSA en raison 
d'une défaillance de la recherche DNS.
```

**Cause probable :** les deux redémarrages de SRV-AD-01 en mode DSRM (nécessaires 
pour la restauration faisant autorité) ont interrompu temporairement le service 
d'annuaire, ce qui a empêché la réplication de se terminer correctement à ce 
moment-là.

**Diagnostic :**
- `ipconfig /all` sur SRV-AD-02 : configuration DNS correcte (serveur primaire 
  SRV-AD-01, secondaire lui-même).
- Zone `_msdcs.meyes.local` présente et intégrée à l'annuaire, enregistrements 
  SRV et alias CNAME du contrôleur présents et à jour.

→ Le DNS n'était donc pas réellement en cause : l'erreur était une trace laissée 
  par les redémarrages DSRM, jamais nettoyée faute d'une synchronisation forcée 
  depuis.

**Résolution :**
```powershell
repadmin /syncall /AdeP
```

![Réplication corrigée](09-replication-corrigee.png)
