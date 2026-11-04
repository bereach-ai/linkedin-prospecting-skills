[English](README.md) | Français

<p align="center">
  <a href="https://bereach.ai/fr/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills">
    <img src="assets/hero.jpg" alt="Le pack LinkedIn pour prospecter avec Claude : six skills Claude par BeReach" width="900" />
  </a>
</p>

# Skills Claude pour la prospection LinkedIn

**Six skills Claude qui trouvent les bonnes personnes, écrivent à chacune dans votre voix, et mesurent ce qui marche.**

Les utilisateurs de BeReach obtiennent **65 % d'invitations acceptées, contre 21 % en moyenne dans le secteur**, et 22 % de taux de réponse sur les campagnes actives ([source](https://bereach.ai/fr/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills)). Ces six skills sont la méthode que nous avons construite sur ce travail.

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22C55E.svg" alt="Licence : MIT"></a>
  <img src="https://img.shields.io/badge/Claude_Code-ready-D97757?logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/claude.ai-ready-D97757" alt="claude.ai et Claude Desktop">
  <img src="https://img.shields.io/badge/Agent_Skills-SKILL.md-8A63D2" alt="Agent Skills (SKILL.md)">
  <a href="https://github.com/bereach-ai/linkedin-prospecting-skills/stargazers"><img src="https://img.shields.io/github/stars/bereach-ai/linkedin-prospecting-skills?style=social" alt="Étoiles GitHub"></a>
</p>

<p align="center"><a href="README.md">Read in English</a></p>

La plupart des prospections LinkedIn échouent de la même façon : les mauvaises personnes, un message qui récite
leur intitulé de poste, et aucun moyen de savoir ce qui a marché. Ces skills donnent à Claude la méthode des
meilleurs vendeurs. Claude range vos leads dans 2 à 4 personas, apprend votre voix à partir des messages qui ont
déjà eu une réponse, écrit un modèle par persona avec un fait réel sur chaque personne, et lit les résultats à
7 jours pour que chaque test soit meilleur que le précédent.

**Rien ne part sans votre oui.** Vous validez chaque invitation et chaque message.

## Installation

Choisissez-en une. La première est la plus rapide.

**Ce qui marche sans BeReach :** les fiches persona et la carte de voix travaillent sur ce que vous collez, et
chaque framework est dans les fichiers des skills, à lire et à réutiliser. Trouver les personnes, le fait sur
chaque lead, l'envoi et les résultats à 7 jours demandent [BeReach](#encore-mieux-avec-bereach).

Choisissez une seule méthode d'installation, pas deux, sinon chaque skill apparaît en double.

### 1. Collez ceci dans Claude Code

```text
Installe les skills de prospection LinkedIn depuis https://github.com/bereach-ai/linkedin-prospecting-skills : clone-le dans un dossier temporaire, copie chaque dossier de son skills/ dans ~/.claude/skills/ (remplace toute ancienne copie du même nom), supprime le dossier temporaire, puis lance le skill linkedin-outreach-method.
```

Si Claude vous demande d'ouvrir une nouvelle session, faites-le une fois, puis écrivez : `Lance la méthode de prospection LinkedIn.`

### 2. Plugin Claude Code

```text
/plugin marketplace add bereach-ai/linkedin-prospecting-skills
/plugin install linkedin-prospecting-skills@bereach-skills
```

### 3. Tout agent qui lit les SKILL.md

```bash
npx skills add bereach-ai/linkedin-prospecting-skills
```

### 4. claude.ai et Claude Desktop

1. Activez **Settings > Capabilities > "Code execution and file creation"** ("Create and edit files" dans la nouvelle interface).
   Sur Team ou Enterprise, un admin active d'abord les Skills et l'exécution de code dans **Organization settings > Plugins & skills**.
2. Téléchargez ce dépôt et zippez chaque dossier de `skills/` séparément, avec le dossier à la racine du ZIP.
3. Allez dans **Customize > Skills > "+" > Create skill > Upload a skill**. Envoyez les six, un ZIP par skill,
   puis activez chacun : les skills lisent les références les uns des autres.

À la main dans Claude Code : copiez chaque dossier de `skills/` dans `~/.claude/skills/<nom>/` (tous les projets)
ou `.claude/skills/<nom>/` (un seul projet).

## Les six skills

| Skill | Ce qu'il fait |
|---|---|
| [**linkedin-outreach-method**](skills/linkedin-outreach-method/SKILL.md) | **On commence ici.** Mène toute la boucle : trouver, ranger par persona, votre voix, un modèle par persona, envoyer, mesurer acceptations et réponses à 7 jours. |
| [linkedin-personas](skills/linkedin-personas/SKILL.md) | Construit avec vous 2 à 4 fiches persona et range chaque lead dans une. Une persona, c'est un rôle dans une situation, jamais un intitulé de poste. |
| [linkedin-voice](skills/linkedin-voice/SKILL.md) | Apprend comment vous écrivez à partir de 3 à 5 messages envoyés, affine les points faibles, et vérifie chaque brouillon avec votre carte de voix. |
| [linkedin-messages](skills/linkedin-messages/SKILL.md) | Écrit la note d'invitation, le premier message et deux relances : un framework par type de message, un fait réel par lead. |
| [cold-email](skills/cold-email/SKILL.md) | Trouve les emails pro et écrit une courte séquence par persona, que vous envoyez depuis votre propre boîte. |
| [bereach-setup](skills/bereach-setup/SKILL.md) | Vérifie la connexion et les skills, et nettoie les vieilles mémoires et consignes qui les contredisent. |

Les skills s'appellent entre eux par leur nom. Vous n'avez qu'à lancer le premier.

## Que demander à Claude

Copiez l'une de ces demandes dans Claude une fois les skills installés. Les skills répondent dans votre langue.

```text
Lance ma prospection LinkedIn. Mon site : [votresociete.fr].
```

```text
Voici 4 messages LinkedIn qui ont eu une réponse. Apprends ma voix avec.
```

```text
Fais les fiches persona des gens à qui je vends, puis range cette liste dedans.
```

```text
Écris l'invitation et le premier message pour chaque persona.
```

```text
Montre-moi les brouillons de la semaine à valider.
```

```text
Qu'est-ce qui a marché cette semaine, par persona ? Propose le prochain test.
```

```text
Écris une séquence de cold emails pour les personnes de ma liste.
```

Préparez trois choses et le premier tour ira plus vite : votre site (ou deux phrases sur ce que vous vendez),
vos 3 meilleurs clients et ce qui s'est passé juste avant leur oui, et 3 à 5 messages qui ont eu une réponse.

## Comment ça marche

Chaque étape se termine sur une page. Seules les étapes qui envoient, dépensent ou fixent les mots envoyés en
votre nom attendent votre oui.

```mermaid
flowchart LR
    A[Trouver les bonnes personnes] --> B[Les ranger par persona]
    B --> C[Apprendre votre voix]
    C --> D[Un modèle par persona]
    D --> E[Vous validez chaque message]
    E --> F[Résultats à 7 jours]
    F --> G[Prochain test : un seul changement]
    G -->|le gagnant devient le modèle| D
```

1. **Trouver.** Qui correspond à votre client idéal, en commençant par les personnes déjà dans votre réseau, puis de nouvelles recherches.
2. **Ranger par persona.** 2 à 4 fiches. L'intitulé trouve la fiche ; la fiche écrit le message.
3. **Votre voix.** Votre bonjour, votre signature et vos mots sont gardés. La technique affine ce qui est faible.
4. **Un modèle par persona.** Chaque type de message a son framework. Chaque lead reçoit un fait vrai qui le concerne.
5. **Vous validez.** Les brouillons arrivent par lots. Rien ne part avant votre oui.
6. **Résultats à 7 jours.** Acceptations et réponses, comparées au même âge, par persona.
7. **Prochain test.** Un seul changement à la fois. Le gagnant devient le nouveau modèle.

## Construit sur des preuves, pas sur des intuitions

Chaque règle d'un skill renvoie à une source dans [`research/`](research/README.md) (en anglais) : qui sont les
experts, ce que dit chaque framework, ce qui est prouvé et ce qui relève du folklore. Chaque affirmation porte son
niveau de preuve, de **Official** et **Measured** jusqu'à **Practice** (la méthode d'un expert reconnu que
personne n'a mesurée) et **Folklore** (répété partout, aucune source trouvée).

| Expert ou étude | Ce que les skills en retiennent | Preuve |
|---|---|---|
| Becc Holland | Le principe : chaque message s'ouvre sur un fait vrai qui concerne la personne | Practice |
| Wind et Cardozo (1974) | L'ICP choisit les entreprises, la persona choisit les personnes | Practice |
| Adele Revella | Pourquoi chaque persona achèterait, écrit sur sa fiche | Practice |
| Bob Moesta | Les forces qui rendent quelqu'un prêt à changer | Practice |
| Eugene Schwartz | Parler de leur problème, pas de votre produit | Practice |
| Neil Rackham | Relier chaque bénéfice à ce qu'ils ont dit, dans une réponse | Measured (vendor : son propre cabinet, 35 000 appels observés, jamais répliqué) |
| Robert Cialdini | Un vrai pair comme preuve dans une relance, jamais une foule | Measured, réplications mitigées |
| Josh Braun, Chris Voss | La dernière relance laisse une porte de sortie simple | Practice |
| Wang et al. (2025) | 3 à 5 vrais messages suffisent pour apprendre une voix | Measured (plus de 400 auteurs, six modèles) |
| O'Keefe et Hoeken (2021) | Les preuves persuadent, le cadrage en gain ou en perte non | Measured (1 149 études) |
| Chapman (2008) | Une persona à 9 attributs ou plus ne correspond à presque personne | Measured |
| Kohavi, Evan Miller | Un seul changement par test, taille d'échantillon fixée avant de regarder | Measured |

Ce sur quoi tous les dossiers s'accordent ([research/README.md](research/README.md)) :

- **La pertinence fait le travail, les astuces ajustent.** Une vraie raison liée au rôle ou à l'activité récente
  du lecteur est le levier le plus fort dans toutes les sources.
- **Le problème avant le produit, l'intérêt avant le rendez-vous, un non facile.**
- **Court, précis, simple.** 2 à 4 phrases pour un premier message LinkedIn, un fait vérifiable.
- **Mesurez les vôtres.** Même persona, même semaine, répartition au hasard, lecture à 7 jours.

La recherche dit aussi honnêtement ce qu'elle ne sait pas : personne n'a testé en conditions contrôlées un
framework d'écriture contre un autre, ni des fiches persona contre pas de fiches du tout. Les skills en font des
tests à mener sur vos propres chiffres.

Commencez par [method](research/method/README.md), [personas](research/personas/README.md),
[voice](research/voice/README.md), [linkedin-messages](research/linkedin-messages/README.md) et
[behavioural-science](research/behavioural-science/README.md).

## Encore mieux avec BeReach

Les skills sont gratuits à lire, modifier et partager. Avec [BeReach](https://bereach.ai/fr/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills)
connecté à Claude, ils mènent toute la boucle :

- **Trouver les personnes de chaque persona**, chacune avec une raison de lui écrire maintenant, datée quand
  il y en a une, sans vos clients ni vos concurrents.
- **Envoyer ce que vous validez** depuis votre propre compte LinkedIn : invitations, premiers messages, relances.
- **Lire les réponses** pour que chacune reçoive le bon message suivant.
- **Mesurer acceptations et réponses à 7 jours**, par persona, et garder vos fiches persona et votre carte de
  voix d'une conversation à l'autre.

Pour l'installer, donnez une ligne à Claude :

```text
set up bereach - https://bereach.ai/llms.txt
```

Claude connecte BeReach, puis propose d'installer les six skills. Les 14 premiers jours sont gratuits.
[Voir comment ça marche](https://bereach.ai/fr/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills).

## Questions fréquentes

<details>
<summary><b>Faut-il BeReach ?</b></summary>

Pour mener toute la boucle, oui. Sans BeReach, les fiches persona et la carte de voix travaillent sur ce que
vous collez, et la méthode et les frameworks de messages sont dans les fichiers des skills, à lire et à
réutiliser. Trouver les personnes, le fait sur chaque lead, l'envoi de ce que vous validez, la lecture des
réponses et la mesure à 7 jours demandent BeReach.
</details>

<details>
<summary><b>Quel Claude faut-il ?</b></summary>

Pour les skills : Claude Code, ou claude.ai et Claude Desktop avec n'importe quel abonnement et l'exécution de
code activée (sur Team et Enterprise, un admin active d'abord les Skills). Pour BeReach : un abonnement Pro,
Max, Team ou Enterprise. Les autres agents qui lisent les fichiers SKILL.md peuvent les charger avec `npx skills add` ; ils
sont écrits et testés pour Claude.
</details>

<details>
<summary><b>Est-ce que les messages partent tout seuls ?</b></summary>

Non. Chaque invitation et chaque message vous est montré d'abord et ne part qu'après votre oui.
</details>

<details>
<summary><b>Quelles langues ?</b></summary>

Les pages que Claude vous montre sont dans votre langue, et la carte de voix est gardée par langue : vous pouvez
écrire à des leads dans plusieurs langues. Les skills vouvoient par défaut (vous en français, Sie en allemand)
et passent au tu si le lead vous tutoie.
</details>

<details>
<summary><b>C'est gratuit ?</b></summary>

Oui. Les skills et la recherche sont sous licence MIT : utilisez-les, modifiez-les, partagez-les. BeReach est un
service payant, avec 14 jours gratuits.
</details>

<details>
<summary><b>Comment mettre à jour ?</b></summary>

Plugin : `/plugin marketplace update bereach-skills`, puis `/plugin update linkedin-prospecting-skills@bereach-skills`
(ou activez la mise à jour automatique de bereach-skills sous Marketplaces dans `/plugin`). Skills CLI : relancez `npx skills add bereach-ai/linkedin-prospecting-skills`.
À la main : récupérez la dernière version de ce dépôt et copiez à nouveau les dossiers de `skills/`.
</details>

## Historique des étoiles

Si ces skills vous aident à décrocher un rendez-vous, une étoile aide la personne suivante à les trouver.

<a href="https://star-history.com/#bereach-ai/linkedin-prospecting-skills&Date">
  <img src="https://api.star-history.com/svg?repos=bereach-ai/linkedin-prospecting-skills&type=Date" alt="Historique des étoiles" width="600" />
</a>

## Fait par BeReach

BeReach trouve les bonnes personnes à contacter sur LinkedIn, chacune avec une vraie raison de lui écrire
maintenant, et Claude écrit le premier message dans votre voix. Plus de 1 000 équipes nous ont rejoints cette année.

Offert par Benjamin Benoudis, cofondateur de BeReach.
[Essayez gratuitement pendant 14 jours](https://bereach.ai/fr/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills).

Contributions : voir [CONTRIBUTING.md](CONTRIBUTING.md) (en anglais).

## Licence

[MIT](LICENSE)
