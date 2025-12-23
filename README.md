
<img width="945" height="350" alt="image" src="https://github.com/user-attachments/assets/6cc7699d-14ed-4824-91f5-e769aeb49602" />
<img width="945" height="277" alt="image" src="https://github.com/user-attachments/assets/1fea5afa-784a-4994-8ec0-0483b4a687cb" />
<img width="945" height="471" alt="image" src="https://github.com/user-attachments/assets/5b3b6e8a-ea18-4aca-8c71-363558eb4194" />
Les captures ci-dessous illustrent le bon fonctionnement du pipeline Multibranch Jenkins mis en place pour ce TP.

Elles montrent le processus complet de scan du dépôt GitHub, durant lequel Jenkins récupère les branches distantes, détecte automatiquement la branche main et identifie la présence du fichier Jenkinsfile.
Une fois les critères validés, Jenkins planifie et lance le build pour la branche concernée.

Les captures mettent également en évidence que :

une seule branche a été traitée,

aucun pull request n’a été détecté,

l’indexation s’est terminée sans erreur,

le statut final est SUCCESS, confirmant que le pipeline est correctement configuré.

La dernière capture montre la configuration du webhook GitHub, utilisée pour automatiser le déclenchement du pipeline après chaque push sur le dépôt.
Le succès de la livraison du webhook confirme la bonne communication entre GitHub et Jenkins.
