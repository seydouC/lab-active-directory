## Étape 7 – DFS : espace de noms et réplication

**Objectif :** accéder au dossier partagé par un chemin unique `\\meyes.local\partage-dfs\partage`, avec deux copies synchronisées sur SRV-AD-01 et SRV-AD-02.

### Ce que j'ai fait
1. Création d'un espace de noms de domaine `\\meyes.local\partage-dfs` (mode Windows Server 2008) sur SRV-AD-01, avec la racine `C:\DFSRoots\partage-dfs`.
2. Ajout de SRV-AD-02 comme second serveur d'espaces de noms, pour que la racine reste disponible si SRV-AD-01 tombe.
3. Création du dossier DFS `partage` avec deux cibles : `\\SRV-AD-01\partage` et `\\SRV-AD-02\partage`.
4. Création d'un groupe de réplication DFS-R : maille pleine, membre principal SRV-AD-01, dossier répliqué `C:\partage` sur les deux serveurs.

### Vérifications
- Sur SRV-AD-02, les 4 dossiers et le fichier de test sont présents après la réplication.
- Depuis CLIENT-WINDOWS10 avec mamadou.coulibaly : INFORMATIQUE est accessible, COMPTABILITE est refusé.
- Avec SRV-AD-01 éteint : INFORMATIQUE reste accessible, DIRECTION est refusé.

### À retenir
- DFS-N donne le chemin unique, DFS-R synchronise les copies.
- DFS-R réplique les permissions NTFS, mais pas les permissions de partage.

### Captures
![Espace de noms créé](captures/02-namespace-cree.png)
![Deux serveurs d'espaces de noms](captures/03-serveurs-espaces-de-noms.png)
![Deux cibles actives](captures/16-deux-cibles-actives.png)
![Récapitulatif du groupe de réplication](captures/14-recapitulatif-groupe-replication.png)
![Groupe de réplication créé](captures/15-groupe-replication-cree.png)
![Contenu répliqué sur SRV-AD-02](captures/17-ad-02-sous-dossiers.png)
![INFORMATIQUE accessible](captures/22-client-informatique-ok.png)
![COMPTABILITE refusé](captures/23-client-comptabilite-refuse.png)
![SRV-AD-01 éteint](captures/24-srv-ad-01-eteint.png)
![INFORMATIQUE accessible, SRV-AD-01 éteint](captures/25-client-informatique-ad-01-eteint.png)
