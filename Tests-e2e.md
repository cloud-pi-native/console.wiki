<!-- owner: Automata | zone: technical | purpose: tests de bout en bout Playwright -->
# Tests de bout en bout

Les parcours se jouent avec Playwright depuis le dossier `playwright` du dépôt. Lancez `pnpm playwright:test` quand une contribution touche un parcours utilisateur.

Un changement systémique du réconciliateur se prouve par un test e2e dédié. Un parcours utilisateur ou un changement systémique passe par Playwright. Le référentiel fonctionnel de la recette sert de repli pour les cas non couverts.

La référence des commandes vit dans `playwright/README.md` du dépôt.
