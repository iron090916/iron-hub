IRON HUB V1.5 — CLOUD & COMPTES

NOUVEAUTÉS
- Configuration Supabase conservée sur l'appareil.
- Session utilisateur restaurée au retour sur l'application.
- Renouvellement du jeton via refresh_token.
- Synchronisation manuelle vers le cloud et restauration avec confirmation.
- Synchronisation automatique facultative après les modifications locales.
- Sauvegarde locale maintenue comme fonctionnement prioritaire.

CONFIGURATION REQUISE
1. Crée un projet sur https://supabase.com/.
2. Dans Project Settings > API, copie l'URL du projet et la clé publique anon/publishable.
3. Dans SQL Editor, exécute le SQL affiché dans IRON HUB > Cloud & sécurité.
4. Dans Authentication > URL Configuration, ajoute l'URL GitHub Pages comme Site URL et Redirect URL si demandé.
5. Dans IRON HUB > Cloud & sécurité, colle l'URL et la clé publique, puis crée un compte ou connecte-toi.
6. Clique d'abord sur « Envoyer vers le cloud » pour créer la première sauvegarde.
7. Sur un autre appareil, saisis la même configuration, connecte-toi puis « Restaurer depuis le cloud ».
8. Active ensuite la synchronisation automatique sur les appareils souhaités.

SÉCURITÉ
- Utilise uniquement la clé publique anon/publishable dans le navigateur.
- N'utilise JAMAIS service_role ou une clé secrète dans cette application.
- La table iron_hub_data doit avoir RLS activé et une politique limitant chaque ligne à auth.uid() = user_id.
- Les jetons de session sont stockés dans le stockage local du navigateur pour permettre la reconnexion. Protège les appareils et déconnecte-toi sur les appareils partagés.
- L'auto-sync est désactivée par défaut. Elle ne s'active qu'après connexion et reste réglable appareil par appareil.
- Les fichiers stockés dans IRON FILES et les données de IndexedDB ne sont pas inclus dans le document JSON synchronisé dans cette version.
- Fais une exportation locale avant toute restauration cloud : la restauration remplace les données structurées locales.

DÉPLOIEMENT
Remplace les fichiers du dépôt GitHub par ceux de cette archive, à la racine de main. Garde GitHub Pages sur main / (root).

V1.5 : gestionnaire de sauvegardes locales (15 points), export/import JSON, sauvegarde automatique avant restauration, diagnostic Auth + table Supabase et garde-fou contre l'écrasement automatique d'une version cloud plus récente.
