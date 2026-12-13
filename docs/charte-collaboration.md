Charte de collaboration

1 convention de nommage des branches
-main : branche principale, toujours stable
-fix/nom-correction : pour corriger un bug
-docs/nom-doc :pour la documentation
-toujours en minuscules, avec des tirets, pas d'espaces.

2 Regles des commits
- Un commit = une seule chose a la fois
- Message court, clair, en français, au present
- Exemple : "Ajouter la charte collaboration"
- Ne jamais commiter du code qui ne marche pas.

3 Criteres de revue
- Le code fonctionne et ne casse pas ce qui existait.
- Le message de commit est clair.
- Le code est lisible, commente si necessaire.
- Aucun fichier inutile ou met de passe dans le commit.
- Au moin une personne relit avant de fusionner.

4 Traitement des conflits
- Ne jamais forcer avec push --force sur main.
- Quand il ya un conflit, on s'arrete et on discute.
- On ouvre le fichier, on choisit la bonne version ensemble.
- On teste apres avoir resolu, puis on commit la resolution.
- Si on ne comprend pas, on demande de l'aide.

5 Definition of Done( dand c'est fini ?)
- L travail est termine et teste.
- La documentation est a jour.
- La revue par par est validee.
- Le code est fusionne sur main.
- Les preuves sont dans le dossier preuves/.
-