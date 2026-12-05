# Guide : soumettre et cadrer son besoin avec BMAD, une session par agent

Ce guide explique comment faire avancer **video-manager** avec la BMAD Method v7 dans Claude Code, en ouvrant **une session dédiée par agent**, et en laissant l'**orchestrateur** porter le suivi à votre place.

## 0. Prérequis (une seule fois)

Sur votre PC (Windows, dossier `C:\Users\maxim\repos\video-manager`) :

1. **Node.js 22+**, **npm** et **Git** installés.
2. **uv** installé (les scripts BMAD l'utilisent) : dans PowerShell,
   `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
3. Récupérer l'installation : une fois la PR fusionnée, `git pull` dans le dossier du dépôt. Tout est déjà installé et configuré (`.claude/skills/`, `_bmad/`).
4. Lancer Claude Code dans le dossier du dépôt, puis vérifier : `/bmad status` (le BMad Agent doit indiquer une installation à jour).

> Mettre BMAD à jour plus tard : dites « bmad update » dans Claude Code, ou `npx bmad-method update` puis `/bmad setup`.

## 1. Le principe en 30 secondes

- **Un seul point d'entrée : `/orchestrateur-bmad`.** Vous lui dites ce que vous voulez ; il note votre besoin, sait où en est le projet et vous dit quelle session ouvrir.
- **Une session neuve par agent.** Chaque agent BMAD travaille avec un contexte propre. Entre deux agents : `/clear` (ou fermez Claude Code et relancez-le).
- **Les documents font le lien, pas votre mémoire.** Chaque agent écrit son livrable dans `_bmad-output/`. L'agent suivant le relit. Vous n'avez rien à réexpliquer.
- **L'orchestrateur prépare chaque passation** dans `docs/pilotage/passations/` : un bloc à copier-coller pour ouvrir la session suivante.

## 2. La boucle à répéter

```
/orchestrateur-bmad  →  « prochaine étape »
        ↓  (il écrit docs/pilotage/passations/NN-<agent>.md)
/clear  →  collez le bloc de passation  →  travaillez avec l'agent
        ↓  (l'agent écrit son livrable dans _bmad-output/)
/clear  →  /orchestrateur-bmad  →  « j'ai fini la session de <agent> »
        ↓  (il relit, résume dans JOURNAL.md, met ETAT.md à jour, prépare la suite)
```

Vous ne faites que trois choses : **répondre aux questions de l'agent**, **valider son livrable**, **revenir voir l'orchestrateur**.

## 3. Les sessions, dans l'ordre

### Session 0 — Cadrage avec l'orchestrateur
- Commande : `/orchestrateur-bmad`
- Dites-lui votre besoin en vrac, par exemple :
  > Note ce besoin : je veux générer automatiquement des vidéos courtes (format vertical) à partir de <source : articles, scripts, images…> et les publier sur <TikTok / YouTube Shorts / Instagram Reels…> selon un calendrier. Budget : <…>. Contraintes : <…>. Je considère que c'est réussi si <…>.
- Points à trancher dès maintenant (il vous les demandera s'ils manquent) : réseaux visés, type et durée des vidéos, d'où vient le contenu, part d'automatique et de validation manuelle, outils de génération envisagés (IA vidéo, voix, montage), budget, critère de réussite.
- Une fois, en session séparée : `/bmad-project-context` pour créer le fichier `AGENTS.md` qui guidera tous les agents.

### Session 1 — Mary, analyste (brief et recherche)
- Commande : `/bmad-agent-analyst`
- But : vérifier que le problème vaut la peine et écrire le **brief** (le document qui dit pourquoi et pour qui).
- Option utile ici : demandez à Mary une recherche (`/bmad-deep-recon` en session dédiée) sur les API de publication des réseaux (quotas, règles d'automatisation, validation des applications) et sur les outils de génération vidéo. Ce sont les risques n°1 de ce projet.
- Livrable : `_bmad-output/brief-*.md`. **Vous validez.**

### Session 2 — John, chef de produit (PRD)
- Commande : `/bmad-agent-pm`
- But : le **PRD** (document d'exigences produit) : objectifs mesurables (OKR), règles non négociables, capacités (par ex. « générer », « planifier », « publier », « suivre les performances »).
- Génération + publication = plusieurs capacités liées : John proposera probablement un PRD **d'initiative** (`prd`).
- **Vous validez.**

### Session 3 — Sally, UX (optionnelle)
- Commande : `/bmad-agent-ux-designer`
- Seulement si vous voulez une interface (tableau de bord pour valider les vidéos, calendrier de publication…). Sinon, sautez-la.

### Session 4 — Winston, architecte
- Commande : `/bmad-agent-architect`
- But : l'**ossature technique** (`arch-spine`) : langage, services de génération, stockage des vidéos, planificateur, connecteurs par réseau, gestion des jetons d'accès, sécurité.
- **Vous validez** les grands choix techniques.

### Session 5 — Sofia, product owner (découpage)
- Commande : `/bmad-agent-po`
- But : transformer le PRD en **initiative → epics → stories** (tickets dans `_bmad-output/<initiative>/tickets/`).
- Sofia peut vous renvoyer vers John, Sally ou Winston pour préciser un epic (« inception d'epic ») : à chaque fois, **nouvelle session**.
- Dans BMAD v7, Sofia remplace l'ancien Scrum Master : c'est elle qui tient le tableau des stories (`what's ready`, `status of`).

### Sessions 6 — Amelia, développeuse (une session par story)
- Commande : `/bmad-build <story>` (ou `/bmad-agent-dev` pour discuter de comment construire).
- Une **story = une session neuve**. Amelia planifie, code, fait relire et vérifie.
- Pour vous décharger : demandez à l'orchestrateur **« lance les stories prêtes »**. Après votre accord, il les fait construire une par une en autonomie (`bmad-build-auto`, chaque story dans un contexte neuf) et s'arrête au premier blocage.

### Sessions 7 — Revue et QA
- `/bmad-code-review` : revue par plusieurs relecteurs indépendants.
- `/bmad-qa-generate-e2e-tests` : tests de bout en bout sur les fonctionnalités terminées.
- Dans BMAD v7, ces deux skills remplacent l'ancien agent QA.

### Session 8 — Clôture d'un epic
- `/bmad-retrospective` quand toutes les stories d'un epic sont terminées, puis Sofia ferme l'epic.

### À tout moment
- **Votre besoin change** : dites-le à l'orchestrateur (« note ce besoin : … »). S'il touche quelque chose de déjà validé, il vous proposera une session **Sofia en mode REPLAN**, qui détermine ce qu'il faut refaire.
- **Doute sur la méthode** : `/bmad` (le BMad Agent répond à partir de l'aide officielle installée).
- **Plusieurs avis d'un coup** : `/bmad-party-mode` réunit plusieurs agents dans une même discussion.

## 4. Où trouver quoi

| Quoi | Où |
|---|---|
| Votre besoin (boîte de réception) | `docs/pilotage/BESOIN.md` |
| Tableau de bord | `docs/pilotage/ETAT.md` |
| Décisions et questions ouvertes | `docs/pilotage/JOURNAL.md` |
| Prompts de passation | `docs/pilotage/passations/` |
| Livrables BMAD (brief, PRD, archi, tickets) | `_bmad-output/` |
| Configuration BMAD | `_bmad/config.toml` (équipe), `_bmad/custom/*.user.toml` (perso, non versionné) |
| Skills BMAD et orchestrateur | `.claude/skills/` |

## 5. Option : une conversation par phase dans le projet Claude

Si vous travaillez dans le projet Claude « video-manager » (claude.ai), vous pouvez demander au coordinateur du projet d'**ouvrir un fil dédié par phase BMAD** (« ouvre un fil pour la session de John sur le PRD »). Collez-y le bloc de passation préparé par l'orchestrateur : le fil travaille sur le dépôt, et vous retrouvez chaque phase dans son propre fil.

## 6. Bonnes pratiques

- Validez chaque livrable avant de passer à l'agent suivant : c'est ce qui évite de reprendre le travail plus tard.
- Ne mélangez pas deux agents dans une même session : le contexte se pollue et les décisions se perdent.
- Faites un commit Git après chaque livrable validé (`_bmad-output/` et `docs/pilotage/` sont versionnés).
- Ne laissez jamais un agent publier sur un vrai compte de réseau social sans votre accord : utilisez des comptes de test au début.

Sources : [installation BMAD](https://docs.bmad-method.org/start/install-bmad/), [les agents BMAD](https://docs.bmad-method.org/agents/agents/), et l'aide installée dans `.claude/skills/bmod-method/help/`.
