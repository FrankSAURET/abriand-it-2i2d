# À faire

1. ✅ Aucune traduction de ce projet, il reste en français uniquement. Ajouter ça aux contraintes locales.
2. ✅ Utiliser les contraintes CalVer et les autres contraintes locales.
3. ✅ Ajouter l'extension `electropol-fr.drawio-diagrams-editor`.
4. ✅ Mettre à jour le README et le changelog.
5. ⬜ Frank : première publication sur Open VSX à la main, puis politique Trusted Publishing Open VSX (`FrankSAURET/abriand-it-2i2d`, `publier.yml`, `marketplace`).

# Journal

## v2026.12.0.5
1. ✅ Publication 2026.12.0 préparée : version, CHANGELOG daté du 16 décembre 2026 (pack C/C++, Open VSX).
2. ✅ Flux `publier.yml` : étape Open VSX (Trusted Publishing) après le Marketplace, `ovsx` 1.3.0 exacte.
3. ✅ README : Pylance et C/C++ Extension Pack signalés absents d'Open VSX.
4. ✅ `CLAUDE.md` : procédure Marketplace puis Open VSX.
5. ℹ️ Open VSX refuse le Trusted Publishing tant que l'extension n'y existe pas : étape Open VSX en échec attendu cette fois, première version à déposer à la main.

## v2026.10.0.3
1. ✅ Publication par Trusted Publishing (OIDC) : flux `.github/workflows/publier.yml` (étiquette `v<version>`, environnement `marketplace`, Marketplace seulement), aucun PAT.
2. ✅ Script `npm run publier` (`scripts/publier.mjs`) : vérifie puis pose et envoie l'étiquette ; `--dry-run` construit le `.vsix`.
3. ✅ `@vscode/vsce` figée en devDependency exacte `4.1.1` (OIDC fonctionnel).
4. ✅ `CLAUDE.md` créé : section « Publication — Trusted Publishing, AUCUN PAT ».
5. ⏳ Frank : déclarer la politique Trusted Publishing sur la page éditeur electropol-fr du Marketplace (`FrankSAURET/abriand-it-2i2d`, `publier.yml`, `marketplace`).

## v2026.10.0.2
1. ✅ Télémétrie VS Code forcée à `off` dans `configurer` ; `CURRENT_VERSION` passé à 2026.10.0 pour relancer la configuration à la mise à jour.
2. ✅ Retrait de `intellsmi.comment-translate` du pack.
3. ✅ README : section « Confidentialité et données personnelles ».
4. ✅ CHANGELOG daté du 18 octobre 2026 (publication préparée, non publiée).
5. ℹ️ Aucune traduction à faire : projet monolingue français.

## v2026.8.0
1. ✅ Ajout de la contrainte locale de langue française.
2. ✅ Passage à CalVer et ajout du `buildNumber`.
3. ✅ Ajout de Draw.io au pack.
4. ✅ Mise à jour de la documentation.