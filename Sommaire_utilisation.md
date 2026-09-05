Ce dossier centralise les instructions contextuelles et les modes de raisonnement (Skills) injectés à l'assistant pour standardiser les interventions techniques, garantir la robustesse des automatisations et structurer le code.

1. 01_thinking_mode.md — Type de Thinking / Mode de Raisonnement
Objectif : Définir la posture analytique générale de l'assistant (approche structurée, micro-blocs, pas de bavardage).

Quand l'utiliser : En amorce de chaque session technique complexe pour cadrer le format des réponses et exiger un raisonnement factuel orienté résultat.

2. 02_idempotence.md — Idempotence & Anti-Doublon
Objectif : Garantir qu'une même action ou exécution déclenchée plusieurs fois ne corrompt pas la donnée et ne génère pas de doublons.

Quand l'utiliser : Avant de concevoir ou valider un flux d'automatisation (Make, n8n, Webhook, Google Sheets) pour contrer les pannes réseau et les exécutions en double.

3. 03_staging_cache.md — Isolation Staging & Cache
Objectif : Sécuriser les flux de données par une mise en cache locale et un isolement des environnements de travail.

Quand l'utiliser : Lors de la mise en place de scripts de scraping Python ou de pipelines dbt pour garantir une re-jouabilité à froid sans perte de requêtes.

4. 04_diagnostic.md — Diagnostic par Brique Logique
Objectif : Isoler la source d'une panne de manière méthodique par couches logicielles, en s'affranchissant des fausses pistes matérielles.

Quand l'utiliser : Face à un incident système, réseau ou CLI ([CLI_TOOLS], [GPU_LINUX], [HARDWARE_RESEAU]) pour tracer l'erreur logicielle sans se focaliser sur le matériel.

5. 05_simplification.md — Simplification Récursive (80/20)
Objectif : Appliquer le principe de Pareto pour éliminer le superflu, réduire la dette technique et isoler les leviers d'efficacité majeurs.

Quand l'utiliser : Pour tout problème complexe ou architecture multi-composants, afin d'aller à l'essentiel rapidement.