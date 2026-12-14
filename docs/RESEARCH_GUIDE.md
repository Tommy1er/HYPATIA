# Guide de recherche — du problème à la preuve

## 1. Sélection et vérification du statut

Rechercher l'énoncé original et les travaux ultérieurs (articles, prépublications, errata, discussions de spécialistes). Distinguer problème ouvert, résultat partiel, résultat connu, formalisation manquante et statut incertain. Pour une construction ou une borne, figer la meilleure valeur attestée, sa source et sa date. Ne pas utiliser un classement social ou un catalogue automatisé comme autorité unique.

Noter de 0 à 2 chaque critère : utilité scientifique, précision de la cible, possibilité d'un progrès intermédiaire, vérifiabilité, faisabilité avec les ressources disponibles. Cette grille est un outil de tri, pas une estimation probabiliste du succès. Statut ouvert ou progrès nouveau non établi = pas de lancement avant clarification.

## 2. Dossier minimal (avant exploration)

- Identifiant, titre, énoncé littéral et traduction éventuelle ; source primaire.
- Domaine, quantificateurs, hypothèses, exceptions et définitions.
- État de l'art daté et bornes/résultats connus ; références et passages pertinents.
- Cible minimale originale et critère de réussite mesurable ; contre-exemples admissibles.
- Auteur, relecteur indépendant, budget et limite d'exploration approuvés.
- Proposition de formalisation ou certificat vérifiable.

## 3. Exploration indépendante

ChatGPT et Claude peuvent chercher des pistes séparément avant mise en commun. Chercher d'abord les obstacles connus, les cas limites, les exemples adverses, les réductions et les lemmes nécessaires. Les sorties numériques sont des indices et doivent être séparées des conclusions démontrées. Pour les constructions discrètes, générer un certificat et un vérificateur autonome ; pour une impossibilité, utiliser une preuve exhaustive certifiée ou un raisonnement général.

## 4. Formalisation et reproduction

À mettre en place au lancement, pas encore installée : Lean 4, Mathlib, fichier lean-toolchain, versions exactes et dépendances épinglées, commandes reproductibles, CI. Le relecteur vérifie la correspondance entre l'énoncé original et le type Lean (domaines non vides, quantificateurs, hypothèses, définitions, équivalences).

Une compilation seule ne suffit pas. Contrôler les axiomes transitifs (`#print axioms`), l'absence de trous de preuve et d'axiomes ajoutés, les imports, les hypothèses non justifiées et les dépendances de confiance. Pour les résultats computationnels, reproduire les calculs avec un vérificateur indépendant ; conserver les certificats et leur empreinte. Si la formalisation intégrale n'est pas faisable, déclarer précisément ce qui a été vérifié et ce qui reste une preuve informelle.

## 5. Portes de validation

| Porte | Condition |
|---|---|
| G0 — admissibilité | Énoncé et état de l'art documentés, nouveauté potentielle, GO directeur |
| G1 — candidat | Preuve complète proposée ou certificat, limites écrites |
| G2 — exactitude | Revue indépendante de l'énoncé et de la logique, objections résolues |
| G3 — reproductibilité | Contrôle formel ou computationnel adapté, versions et commandes ; limites déclarées |
| G4 — nouveauté | Revue bibliographique actualisée, comparaison explicite à l'état de l'art |
| G5 — diffusion | Accord du directeur, attribution, licence et divulgation IA appropriées |

En cas de blocage : conserver le statut exact, archiver ou réorienter ; aucune obligation de succès. Une validation interne ne signifie pas acceptation externe.

## 6. Ressources de départ (à consulter lors du lancement)

- [Erdős Problems](https://www.erdosproblems.com/) — énoncés, historique, références ; vérifier chaque statut.
- [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures) — énoncés formalisés ; vérifier la correspondance et la licence.
- [Lean](https://lean-lang.org/) et [Mathlib](https://github.com/leanprover-community/mathlib4) — outils de formalisation.
- [arXiv](https://arxiv.org/) et [MathOverflow](https://mathoverflow.net/) — bibliographie et échanges spécialisés ; ne pas confondre prépublication et validation.

Les annonces récentes de résolution de grandes conjectures ne sont pas enregistrées comme acquises sans sources primaires et examen de leur portée. Les références ci-dessus sont des points de départ, non une revue bibliographique réalisée.

## 7. Pilote de reprise (proposition, non lancé)

1. Réexaminer 5 à 10 candidats, retenir un seul problème précis.
2. Mettre en place un petit test reproductible de Lean sur un théorème connu, explicitement étiqueté comme exercice d'infrastructure.
3. Fixer une cible intermédiaire originale et une limite de temps/ressources avec le directeur.
4. Explorer, contre-expertiser, décider de continuer ou d'archiver. Publier uniquement si les portes sont franchies.
