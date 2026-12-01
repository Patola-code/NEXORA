# NEXORA — Liste de tâches

Une application de tâches élégante et responsive, en français, avec sauvegarde automatique dans le stockage local du navigateur.

## Démarrer

Aucune installation ni compilation n'est nécessaire : ouvrez simplement `index.html` dans un navigateur moderne. Pour éviter les restrictions du navigateur sur les fichiers locaux, vous pouvez également lancer un serveur statique depuis le dossier du projet :

```bash
python3 -m http.server 8000
```

Puis ouvrez <http://localhost:8000>.

## Fonctionnalités

- Ajouter une tâche avec Entrée ou le bouton **Ajouter**.
- Marquer les tâches comme terminées ou les supprimer individuellement.
- Filtrer la liste : tout, à faire ou terminées.
- Effacer toutes les tâches terminées en une action.
- Voir le nombre de tâches restantes, terminées et la progression.
- Sauvegarde persistante dans `localStorage` sous la clé `nexora-tasks-v1`.
- Interface responsive, accessible au clavier, avec états vides et message de sauvegarde.

Les données restent dans le navigateur et le profil utilisés ; elles ne sont pas envoyées à un serveur. Effacer les données du navigateur les supprimera.
