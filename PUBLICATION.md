# Post du 19/01 — « Le Runbook : les anti-patterns qui sauvent » (reprise de SKILL_Gemini)

Contexte : premier dépôt du projet Portfolio GitHub. Calé sur la file du calendrier éditorial LinkedIn (post 4, 19/01, Perso). Publication : mardi 19/01 à 12h30 (créneau du cours Portfolio Impactant, module 7). Méthode : template #1 « Leçon apprise à mes dépens ».

## Le texte (brouillon 1, conformité checklist à vérifier, à passer de-ai-ify puis valider par Jab)

---

Mon plus gros bug de 2026 n'était pas dans mon code. Il était dans ma méthode de travailler avec l'IA.

Quelques incidents de l'année :
- Une boucle sans borne qui a mangé 43 Go de RAM et fait tomber le serveur
- Un flag de test qui n'a pas limité et qui a ingéré 191 documents orphelins d'un coup
- Un conteneur nommé « test » qui était en production. Supprimé. La leçon coûtait cher.

La cause ? Le même schéma : une action lancée sans garde-fou, une vérification faite à l'écran mais pas au disque, une hypothèse réessayée en boucle au lieu de changer d'approche.

La solution ? Chaque incident a fini en règle datée dans un runbook personnel. Des règles du type : toute boucle qui attend une réponse externe porte 4 garde-fous. Toute écriture longue se vérifie au disque. Trois échecs consécutifs : stop, résumé, options.

Ces règles vivent désormais dans un dépôt public : runbook-anti-patterns. Des prompts contextuels à copier-coller dans Gemini (ou n'importe quel LLM) pour installer les garde-fous avant la session, pas après la panne. 7 skills, et chaque règle raconte d'abord ce qui s'est mal passé.

Le dépôt est en commentaire. Quelle règle parle le plus à votre histoire ?

#DataAnalyst #Automatisation #IA

---

## Conformité checklist du cours (module 7)

- [x] Hook dans les 2 premières lignes (l'incident personnel)
- [x] Max 2 lignes entre les sauts de ligne
- [ ] 3-5 émojis de structure : à poser à la relecture (la voix de Jab reste sobre)
- [x] CTA final (question)
- [x] 3 hashtags (1 large + 1 niché + 1 IA)
- [ ] De-ai-ify + relecture orthographe
- [ ] Timing : mardi 19/01 12h30
- [ ] Plan d'engagement : répondre aux commentaires dans l'heure

## Le premier commentaire (à préparer)

Le lien GitHub du dépôt (renommé runbook-anti-patterns) + une ligne : « Le README sert la décision en 10 secondes : le problème, les 7 skills, comment utiliser. »

## Variants de format si le carrousel se confirme

- Format #9 carrousel : slide 1 « 3 pannes IA que j'ai vécues cette année », slides 2-4 : un incident par slide (43 Go, 191 documents, le conteneur « test »), slide 5 : la règle qui en est sortie, slide 6 : le dépôt, slide 7 : CTA. Visuels à composer avec le kit ikigai-linkedin (1200x627) ou les images du dépôt
- Format #6 snippet : « les 4 garde-fous d'une boucle qui attend une réponse externe » en code : plus court, plus technique, moins rattaché au dépôt

## Choses à faire avant publication

- [ ] Valider le texte (de-ai-ify + ta voix)
- [ ] Choisir le format (image simple vs carrousel)
- [ ] Renommer le dépôt GitHub et pousser
- [ ] Préparer le premier commentaire
