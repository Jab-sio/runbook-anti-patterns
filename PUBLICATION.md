# Post du 19/01 — « Le Runbook : les anti-patterns qui sauvent » (reprise de SKILL_Gemini)

Contexte : premier dépôt du projet Portfolio GitHub. Calé sur la file du calendrier éditorial LinkedIn (post 4, 19/01, Perso). Règle actée : posts LinkedIn seulement sur les dépôts Data... ce dépôt est la pièce d'ouverture, à arbitrer avec Jab.

## Le texte (brouillon 1, à passer de-ai-ify puis valider par Jab)

---

Mon premier dépôt public part d'un constat : mes plus grosses pannes n'étaient pas des bugs d'inattention, ce sont les mêmes erreurs, recommencées.

L'agent qui retouche la même action en boucle au lieu de changer d'approche. La boucle sans borne qui a mangé 43 Go de RAM. Le flag de test qui n'a pas limité et qui a ingéré 191 documents orphelins. Le conteneur nommé « test » qui était en production.

Chaque incident a fini en règle datée dans un runbook personnel. Ce runbook devient public : runbook-anti-patterns, une bibliothèque de prompts contextuels à copier-coller dans Gemini (ou n'importe quel LLM) pour installer des garde-fous avant la session, pas après la panne.

7 skills : raisonnement 80/20, idempotence des webhooks, scraping résilient, diagnostic par brique logique, direction artistique de prompt.

Ce que je retiens : un garde-fou écrit après une panne vaut dix conseils lus à l'avance. Chaque règle du dépôt raconte d'abord ce qui s'est mal passé.

Le dépôt est en commentaire. Dites-moi quelle règle parle le plus à votre histoire.

---

## Visuels de la publication

- Visuel principal : `runbook-anti-patterns/images/banner.png` (ou une déclinaison 1200x627 à composer avec le kit ikigai-linkedin)
- Alternatives de carrousel : 1 slide par anti-pattern vécu (43 Go, 191 documents, le conteneur « test ») : à monter si le format carrousel se confirme

## Choses à faire avant publication

- [ ] Valider le texte (de-ai-ify + ta voix)
- [ ] Choisir le format (image simple vs carrousel)
- [ ] Renommer le dépôt GitHub et pousser
