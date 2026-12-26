# runbook-anti-patterns

> Des prompts contextuels qui préviennent les pannes que l'IA recommence chaque semaine.
> Chaque règle sort d'un incident réel, daté, réparé. Pas de théorie : des anti-patterns vécus.

![banner](images/banner.png)

## Le problème en 10 secondes

Un assistant IA qui code, automatise ou diagnostique peut sembler parfaitement sain en surface et produire des corruptions, des doublons ou des pannes muettes au disque. Le problème n'est pas son intelligence, c'est l'absence de garde-fous dans son contexte. Ce dépôt en installe.

## Ce que c'est

Une bibliothèque de **prompt-skills** : des blocs de contexte à copier-coller en amorce de session dans Gemini, ou dans n'importe quel LLM. Chaque skill installe une posture : rôle, raccourci mental, règles d'or, pièges à interdire, format de réponse attendu.

Et pour la moitié d'entre eux, chaque règle est accompagnée de **l'anti-pattern vécu** : l'incident réel qui l'a fait naître, avec sa date. Les 43 Go de RAM bouffés par une boucle sans borne. Le flag de test qui a ingéré 191 documents orphelins. Le conteneur nommé « test » qui était en production. Sept jours de panne sur un payload en argv.

## Les 7 skills

| Skill | Thème | Quand l'utiliser |
| --- | --- | --- |
| [01 - Mode de raisonnement](skills/01-mode-raisonnement.md) | Posture analytique, 80/20, idempotence native | Amorce de toute session technique complexe |
| [02 - Mode visuel](skills/02-mode-visuel.md) | Déconstruction d'une intention visuelle, anti rendu IA | Avant toute génération d'image |
| [03 - Automatisation Make & n8n](skills/03-automatisation-make-n8n.md) | Idempotence des webhooks, anti-doublon, typage des payloads | Avant de concevoir un flux d'automatisation |
| [04 - Scraping résilient](skills/04-scraping-resilient.md) | Cache local, retries, re-jouabilité à froid | Avant d'écrire un script d'extraction |
| [05 - Diagnostic système](skills/05-diagnostic-systeme.md) | Diagnostic par brique logique, zéro spéculation matérielle | Face à un incident Linux, réseau, GPU |
| [06 - Prompt visuel : la matière](skills/06-prompt-visuel-matiere.md) | Lumière, optique, micro-défauts, zéro buzzword | Pour des prompts d'image qui visent le réel |
| [07 - Direction artistique de prompt](skills/07-direction-artistique-prompt.md) | Composition asymétrique, lumière directionnelle, palette | Quand un visuel est correct mais plat |

## Comment utiliser

1. Ouvre le fichier du skill qui correspond à ta session
2. Copie le bloc `text` du prompt dans le contexte initial de ta conversation
3. La session porte ensuite la posture : structure de réponse, pièges filtrés, format de livrable

Les skills sont indépendants : tu en charges un, ou tu les combines (01 + 03 pour une session d'automatisation, 02 + 06 + 07 pour une session visuelle).

## La provenance

Ces règles sont extraites d'un runbook personnel tenu au fil des sessions : chaque règle née d'un incident, avec sa date et sa leçon, relue et affinée à chaque récidive. Les anti-patterns publiés ici sont ceux qui parlent au plus grand nombre : doublons, retries réseau, diagnostic, 80/20, validation avant exécution.

Rien n'est théorique. Si une règle est ici, c'est qu'un jour, quelque chose s'est mal passé d'abord.

## Licence

MIT. Copiez, adaptez, réutilisez dans vos propres runbooks.
