[English](README.md) | Français

<p align="center">
  <a href="https://bereach.ai/fr/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills">
    <img src="assets/hero.jpg" alt="Le pack LinkedIn pour prospecter avec Claude : six skills Claude par BeReach" width="900" />
  </a>
</p>

# Skills Claude pour la prospection LinkedIn

**Six skills Claude qui font de votre prospection LinkedIn des conversations : les bonnes personnes invitées, un premier message sur ce qui les occupe aujourd'hui, des relances qui font vivre l'échange, et votre offre seulement quand elle est bienvenue.**

Les utilisateurs de BeReach obtiennent **65 % d'invitations acceptées, contre 21 % en moyenne dans le secteur**, et 22 % de taux de réponse sur les campagnes actives ([source](https://bereach.ai/fr/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills)). Ces six skills sont la méthode que nous avons construite sur ce travail.

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22C55E.svg" alt="Licence : MIT"></a>
  <img src="https://img.shields.io/badge/Claude_Code-ready-D97757?logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/claude.ai-ready-D97757" alt="claude.ai et Claude Desktop">
  <img src="https://img.shields.io/badge/Agent_Skills-SKILL.md-8A63D2" alt="Agent Skills (SKILL.md)">
  <a href="https://github.com/bereach-ai/linkedin-prospecting-skills/stargazers"><img src="https://img.shields.io/github/stars/bereach-ai/linkedin-prospecting-skills?style=social" alt="Étoiles GitHub"></a>
</p>

<p align="center"><a href="README.md">Read in English</a></p>

La plupart des prospections LinkedIn échouent de la même façon : les mauvaises personnes, un pitch dès le
premier message, et personne pour écrire à ceux qui ont accepté. Ces skills donnent à Claude la méthode des
meilleurs vendeurs. Claude vérifie que chaque personne vaut une invitation maintenant, avec une raison datée
quand il y en a une. Chaque personne qui accepte reçoit un premier message sur ce qui l'occupe, avec une seule
question à laquelle on répond en une ligne. Deux relances font vivre la conversation, chaque réponse reçoit une
vraie réponse, et votre offre n'arrive que quand la personne la veut. Si vous vendez à plusieurs types
d'acheteurs, Claude écrit des fiches persona courtes et précises, et l'ICP qui va avec.

**Rien ne part sans votre oui.** Un oui par lot : vous lisez les invitations ou les messages, retirez ceux que
vous voulez, et validez le reste d'un coup. Claude vous parle dans votre langue, et écrit à chacun dans la sienne.

## Installation

Prenez la ligne qui correspond à l'endroit où vous utilisez Claude. Un seul chemin, sinon chaque skill se charge
deux fois.

**Claude Code, Codex, Cursor et les autres agents.** Collez ceci dans votre terminal, ou demandez à votre
assistant de le lancer :

```bash
npx skills add bereach-ai/linkedin-prospecting-skills -g -y
```

Les six skills s'installent pour tous vos projets, sans question. La même ligne les met à jour.

**L'application Claude (web, ordinateur, téléphone).** Allez dans **Customize > Plugins > Add > Add
marketplace** et collez :

```text
bereach-ai/linkedin-prospecting-skills
```

Puis ajoutez le plugin. Il se met à jour depuis ce dépôt, et arrive aussi dans Claude Code. Sur Team ou
Enterprise, un admin doit parfois d'abord autoriser les marketplaces de plugins.

**Ce qui marche sans BeReach :** les fiches persona et la carte de voix travaillent sur ce que vous collez, et
toute la méthode est dans les fichiers des skills, à lire et à réutiliser. Trouver les personnes, lire ce qui
occupe chacune, envoyer ce que vous validez et lire les réponses demandent [BeReach](#encore-mieux-avec-bereach).

## Les six skills

| Skill | Ce qu'il fait |
|---|---|
| [**linkedin-outreach-method**](skills/linkedin-outreach-method/SKILL.md) | **On commence ici.** Ouvre chaque session sur ce qui attend : les personnes qui ont accepté sans message, les réponses, les relances dues. Puis choisit qui vaut une invitation maintenant, et demande un seul oui pour le lot. |
| [linkedin-messages](skills/linkedin-messages/SKILL.md) | Écrit premiers messages, relances et réponses comme une conversation : ce qui occupe la personne aujourd'hui, une question, deux relances avec chacune un angle neuf, et l'offre seulement quand elle la veut. |
| [linkedin-personas](skills/linkedin-personas/SKILL.md) | Quand vous vendez à plusieurs types d'acheteurs : une fiche courte et précise pour chacun (qui, pourquoi maintenant, offre, preuve), et l'ICP derrière. |
| [linkedin-voice](skills/linkedin-voice/SKILL.md) | Apprend comment vous écrivez à partir de vos messages envoyés ou des brouillons que vous corrigez, pour que chaque brouillon sonne comme vous. |
| [cold-email](skills/cold-email/SKILL.md) | Trouve les emails pro et écrit des emails courts et leurs relances, que vous envoyez depuis votre propre boîte. |
| [bereach-setup](skills/bereach-setup/SKILL.md) | Branche BeReach, installe les skills, et nettoie les vieilles mémoires et consignes qui les contredisent. |

Les skills s'appellent entre eux par leur nom. Vous n'avez qu'à lancer le premier.

## Que demander à Claude

Copiez l'une de ces demandes dans Claude une fois les skills installés. Les skills répondent dans votre langue.

```text
Lance ma prospection LinkedIn. Mon site : [votresociete.fr].
```

```text
Je suis de retour. On en est où ?
```

```text
Écris aux personnes qui ont accepté cette semaine.
```

```text
Réponds à mes messages LinkedIn.
```

```text
Qui dois-je inviter ensuite ?
```

```text
Voici 4 messages LinkedIn que j'ai envoyés. Apprends comment j'écris.
```

```text
Écris une séquence de cold emails pour les personnes de ma liste.
```

Préparez deux choses et le premier tour ira plus vite : votre site (ou deux phrases sur ce que vous vendez), et
ce que vos meilleurs clients demandaient juste avant de dire oui.

## Comment ça marche

Chaque session commence par ce qui attend, en une seule réponse, sans question entre les étapes.

```mermaid
flowchart LR
    A[Qui attend ?] --> B[Un premier message à chaque personne qui a accepté]
    B --> C[Répondre aux réponses]
    C --> D[Deux relances quand on ne répond pas]
    D --> E[Inviter les personnes qui valent un message maintenant]
    E -->|un oui par lot| A
```

1. **Qui attend.** Les personnes qui ont accepté sans recevoir de message passent d'abord : les réponses
   viennent de là.
2. **Une conversation, pas un pitch.** Chaque premier message nomme ce qui occupe la personne aujourd'hui, daté,
   et pose une seule question à laquelle on répond en une ligne.
3. **Les réponses.** Sa question d'abord, puis une question sur ce qui est difficile pour elle. L'offre vient
   quand elle nomme un besoin et dit oui pour en entendre parler.
4. **Les relances.** Deux, à 4 puis 6 jours, chacune avec un angle neuf. La dernière laisse une sortie facile.
5. **Inviter.** Les personnes qui correspondent à ce que vous vendez, chacune avec une raison d'écrire
   maintenant quand il y en a une, sans vos clients ni votre équipe.
6. **Un oui par lot.** Vous voyez tout le tableau et le validez en une réponse.
7. **Les résultats.** Après 30 premiers messages, Claude lit les chiffres et les mots des réponses, et change
   une seule chose.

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

- **Trouver les personnes qui valent une invitation**, chacune avec une raison datée de lui écrire maintenant
  quand il y en a une, sans vos clients ni vos concurrents.
- **Lire ce qui occupe chaque personne** avant d'écrire.
- **Envoyer ce que vous validez** : invitations, premiers messages, relances et réponses.
- **Garder vos fiches persona et votre voix** d'une conversation à l'autre.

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
vous collez, et la méthode et les formes de messages sont dans les fichiers des skills, à lire et à réutiliser.
Trouver les personnes, lire ce qui occupe chacune, envoyer ce que vous validez et lire les réponses demandent
BeReach.
</details>

<details>
<summary><b>Quel Claude faut-il ?</b></summary>

Claude Code, ou l'application Claude (web, ordinateur, téléphone) par ses plugins. Pour BeReach : un abonnement
Pro, Max, Team ou Enterprise. Codex, Cursor et les autres agents qui lisent les fichiers SKILL.md les chargent
avec la même ligne `npx skills add` ; ils sont écrits et testés pour Claude.
</details>

<details>
<summary><b>Est-ce que les messages partent tout seuls ?</b></summary>

Non. Chaque invitation et chaque message vous est montré d'abord et ne part qu'après votre oui, un oui par lot.
« Ça me va » n'est pas un oui pour envoyer : Claude attend que vous disiez d'envoyer.
</details>

<details>
<summary><b>Quelles langues ?</b></summary>

Claude vous répond dans la langue où vous lui écrivez, quelle que soit celle de vos leads. Chaque message part
dans la langue de la personne à qui il est destiné, avec le vouvoiement par défaut (vous en français, Sie en
allemand).
</details>

<details>
<summary><b>C'est gratuit ?</b></summary>

Oui. Les skills et la recherche sont sous licence MIT : utilisez-les, modifiez-les, partagez-les. BeReach est un
service payant, avec 14 jours gratuits.
</details>

<details>
<summary><b>Comment mettre à jour ?</b></summary>

Installés avec `npx` : relancez `npx skills add bereach-ai/linkedin-prospecting-skills -g -y`. Installés comme
plugin dans l'application Claude : les mises à jour arrivent seules. Comme plugin Claude Code : `/plugin
marketplace update bereach-skills`, puis `/plugin update linkedin-prospecting-skills@bereach-skills`. Copiés à la
main : supprimez d'abord les six dossiers, puis copiez à nouveau, sinon d'anciens fichiers de référence restent.
</details>

## Historique des étoiles

Si ces skills vous aident à décrocher un rendez-vous, une étoile aide la personne suivante à les trouver.

<a href="https://star-history.com/#bereach-ai/linkedin-prospecting-skills&Date">
  <img src="https://api.star-history.com/svg?repos=bereach-ai/linkedin-prospecting-skills&type=Date" alt="Historique des étoiles" width="600" />
</a>

## Fait par BeReach

BeReach trouve les bonnes personnes à contacter sur LinkedIn, chacune avec une vraie raison de lui écrire
maintenant, et votre Claude ouvre la conversation dans votre voix. Plus de 1 000 équipes nous ont rejoints cette année.

Offert par Benjamin Benoudis, cofondateur de BeReach.
[Essayez gratuitement pendant 14 jours](https://bereach.ai/fr/claude-skills-for-linkedin?utm_source=github&utm_medium=readme&utm_campaign=linkedin-prospecting-skills).

Contributions : voir [CONTRIBUTING.md](CONTRIBUTING.md) (en anglais).

## Licence

[MIT](LICENSE)
