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
![Installation Windows Server Backup](images/01-installation-backup.png)

### 2. Préparation d'un disque dédié
Disque virtuel de 20 Go ajouté, initialisé, monté en `E:` :
```powershell
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E
```
![Disque initialisé](images/02-disque-initialise.png)

### 3. Sauvegarde de l'état système
Sauvegarde du System State vers E:.
![Sauvegarde réussie](images/03-sauvegarde-reussie.png)

### 4. Vérification
```powershell
wbadmin get versions
```
![Identifiant de version](images/04-wbadmin-versions.png)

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

![SID/GUID sur SRV-AD-01](images/05-srv-ad-01-sid-guid.png)
![SID/GUID sur SRV-AD-02](images/06-srv-ad-02-sid-guid.png)

```powershell
Get-Service kdc
```
![KDC Running](images/07-kdc-running.png)

### Reste à traiter
Réplication SRV-AD-02 → SRV-AD-01 en échec (panne préexistante) — étape suivante.
