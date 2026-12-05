IRON HUB V1.1 — PACK WEB

CONTENU
- index.html : application
- manifest.webmanifest : paramètres d'installation PWA
- sw.js : cache hors connexion
- iron-icon.svg : icône

DÉMARRAGE
Pour tester rapidement, ouvre index.html dans un navigateur. Les modules locaux (tâches, notes, budget, projets, fichiers) fonctionnent sans serveur.
Pour installer comme PWA et activer le cache hors connexion, héberge le dossier sur un site HTTPS (ou lance un serveur local).

DONNÉES ET LIMITES
- Tâches, notes, budget, projets et rappels : stockage local du navigateur.
- Fichiers : IndexedDB local au navigateur.
- Notifications : vérifiées lorsque l'application est ouverte. Les notifications push en arrière-plan demandent un serveur push.
- IRON AI : assistant local à réponses prédéfinies/contextuelles, pas un modèle génératif.
- IRON CLOUD : intégration Supabase préparée. Crée un projet, active Auth, exécute le SQL présent dans l'écran Cloud & sécurité, puis renseigne URL et clé publique. N'utilise jamais la clé service_role dans le navigateur.
- La synchronisation cloud actuelle est une sauvegarde JSON manuelle par compte, pas une synchronisation temps réel ni une fusion multi-appareils.
- Le stockage local du navigateur n'est pas un coffre-fort chiffré. Ne stocke pas de secrets ou de données bancaires sensibles.

Pour une mise en production, prévoir HTTPS, règles RLS testées, politique de sauvegarde et vérification de sécurité.
IRON HUB V1.1 - DEPLOYMENT UPDATE
