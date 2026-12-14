# AGENTS.md — règles HYPATIA

## État initial

INCUBATION. Ne pas lancer de travaux, attribuer de tâches, installer d'infrastructure payante, créer d'automatisation ou publier à l'extérieur sans GO explicite du directeur.

## À la reprise

- Lire README.md, MANIFESTO.md, docs/RESEARCH_GUIDE.md et research/REGISTER.md.
- Utiliser un identifiant stable par problème (HYP-001, etc.). Un seul dossier actif à la fois au lancement.
- Figer l'énoncé original, la source et la date ; noter toutes les hypothèses et les quantificateurs. Ne pas modifier la cible pour faciliter une preuve.
- Consigner les sources consultées, les pistes abandonnées, les commandes, versions, graines éventuelles, sorties et limites. Privilégier le calcul exact ; justifier toute approximation.
- Ne jamais déclarer « résolu » sur la seule foi d'un modèle, d'une recherche numérique ou d'une compilation.
- Pour Lean : interdire `sorry`, `admit`, axiomes ad hoc et dépendances non auditées dans une preuve revendiquée ; examiner les axiomes transitifs avec `#print axioms`, vérifier le théorème exact, épingler Lean/Mathlib et reproduire dans un environnement propre. Les axiomes standards doivent être explicités si utilisés. Les scripts et la CI ne sont pas une preuve de nouveauté.
- Auteur ≠ validateur. Le relecteur vérifie séparément l'énoncé, les étapes logiques, le domaine et les preuves auxiliaires. Si co-auteurs, demander une revue extérieure.
- Employer des branches et PR pour les résultats scientifiques ; aucune auto-validation ni fusion d'une preuve non revue.
- Ne pas inventer de citations, de résultats, de métriques, d'accords humains ou de statuts CI. Déclarer les vérifications non exécutées.
- Ne pas envoyer de messages externes ni déposer de prépublication sans GO. Respecter licences et politique de divulgation d'assistance IA du destinataire.
