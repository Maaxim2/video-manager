# video-manager — consignes pour Claude Code

Projet : automatiser la génération et la publication de vidéos sur les réseaux sociaux.

- Réponds toujours en **français**, et rédige les documents en français.
- Le projet suit la **BMAD Method v7** (skills dans `.claude/skills/bmad-*`, config dans `_bmad/`, artefacts dans `_bmad-output/`).
- Point d'entrée unique de Max : **`/orchestrateur-bmad`**. Le registre de pilotage est dans `docs/pilotage/` (BESOIN, ETAT, JOURNAL, passations).
- Règle BMAD : **une session neuve par agent spécialiste** (Mary, John, Sally, Winston, Sofia, Amelia). Ne pas enchaîner deux agents dans la même conversation.
- Guide de travail : `docs/bmad/GUIDE-SESSIONS.md`.
- Ne jamais publier de vidéo sur un réseau social réel, ni pousser/fusionner du code, sans accord explicite de Max.
