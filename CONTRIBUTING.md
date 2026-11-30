\# Guide de contribution : Gestion-notes



\## 1. Organisation des branches



\- `main` : branche stable contenant les versions validées du projet.

\- `develop` : branche centrale d'intégration des fonctionnalités.

\- `feature/\*` : branches dédiées au développement des nouvelles fonctionnalités.

\- `hotfix/\*` : branches dédiées à la correction urgente d'une version stable.



\## 2. Règles de travail



\- Ne jamais travailler directement sur `main`.

\- Ne jamais travailler directement sur `develop`.

\- Créer une branche de fonctionnalité depuis `develop`.

\- Faire des commits réguliers et explicites.

\- Soumettre une Pull Request vers `develop`.

\- Demander une revue de code avant la fusion.

\- Supprimer les branches de fonctionnalité après leur fusion, si elles ne sont plus utiles.



\## 3. Workflow Git



1\. Se positionner sur `develop`.

2\. Mettre à jour `develop`.

3\. Créer une branche `feature/nom-fonctionnalite`.

4\. Réaliser les modifications.

5\. Commiter les modifications.

6\. Pousser la branche sur GitHub.

7\. Créer une Pull Request vers `develop`.

8\. Faire examiner et valider la Pull Request.

9\. Fusionner la Pull Request.



\## 4. Convention des commits



Utiliser les préfixes suivants :



\- `feat:` ajout d'une fonctionnalité.

\- `fix:` correction d'un bug.

\- `docs:` documentation.

\- `test:` ajout ou modification de tests.

\- `refactor:` amélioration du code sans changer son comportement.

\- `chore:` tâches de maintenance.



\## 5. Version stable



La branche `main` ne reçoit que les versions finalisées et validées du projet, à travers une Pull Request depuis `develop` lors d'une release.

