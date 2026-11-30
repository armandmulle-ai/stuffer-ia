# Dofus Stuff IA — starter web

Prototype Next.js pour un assistant expert de création de stuffs Dofus 3.

## Démarrer

Prérequis : Node.js 20+.

```bash
npm install
cp .env.example .env.local
npm run dev
```

Puis ouvrir http://localhost:3000.

## Ce qui fonctionne déjà

- Interface responsive en français.
- Formulaire classe, niveau, élément, budget, serveur, mode PvM/PvP et priorité.
- Présentation de la configuration demandée.
- Structure TypeScript pour les objets, prix et résultats.

Le bouton affiche volontairement un état prototype. Aucun faux équipement ni faux prix n'est présenté comme une recommandation réelle.

## Architecture prévue

1. **Catalogue jeu** — importer et normaliser les équipements Dofus 3 (identifiants, slots, niveau, effets, conditions, panoplies, recettes).
2. **Prix** — fournisseur autorisé par serveur, horodatage et distinction stricte `observed` / `estimated`.
3. **Moteur** — génération de candidats par slot, filtrage des contraintes, optimisation combinatoire et calcul des bonus.
4. **IA explicative** — expliquer les arbitrages, proposer des variantes et reformuler les résultats; elle ne décide pas seule des statistiques.
5. **Validation** — comparer les résultats à des builds de référence et vérifier les calculs en jeu.

## Sources à valider avant production

- Dofusdude API : https://docs.dofusdu.de/dofus3/v1/ (données d'objets Dofus 3).
- MizanBot HDV : https://hdv.mizanbot.net/ (prix observés publiés par serveur; obtenir l'autorisation et un accès technique avant toute intégration).
- Licence, conditions d'utilisation, quotas et règles de cache de chaque fournisseur à examiner avant mise en ligne commerciale.

## Règles qualité non négociables

- Afficher la date et la source de chaque prix.
- Si le prix est absent ou trop ancien, l'afficher comme indisponible ou estimé, jamais comme réel.
- Ne pas dépasser le budget dans les recommandations strictes.
- Vérifier le niveau, les conditions, les slots, les exotiques, les bonus de panoplie et les contraintes de PA/PM/PO.
- Versionner les données du jeu et invalider les caches à chaque mise à jour majeure.
- Ne pas utiliser une API ou des données en violation de leur licence.

## Prochaines étapes de développement

- [ ] Valider le fournisseur de données d'objets et son schéma exact.
- [ ] Obtenir une source de prix autorisée, avec serveur et date de relevé.
- [ ] Écrire les adaptateurs et tests de normalisation.
- [ ] Implémenter l'optimiseur combinatoire et les règles de cumul.
- [ ] Construire la page de résultats (équipements, stats, prix, alternatives).
- [ ] Ajouter comptes, sauvegarde et partage de builds si nécessaire.
