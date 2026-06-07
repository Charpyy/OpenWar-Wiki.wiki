# ⚔️ Factions
> 🌐 **Français** · [English](Factions-EN)

Une **faction**, c'est ton équipe sur OpenWar : un groupe de joueurs qui partagent un **territoire**, un **coffre commun**, des **grades** et des **alliés**. C'est le cœur du serveur — sans faction, tu n'as ni base protégée ni accès aux fonctionnalités d'équipe.

> 📄 Pages liées : **[Permissions de faction](Permissions-de-faction)** · **[Territoire & Claim](Territoire-et-Claim)** · **[Warzone](Warzone)** · **[Boutique de faction](Boutique-de-faction)**

---

## 🆕 Créer une faction

```
/f create <nom>
```

- Tu ne dois **pas déjà** être dans une faction.
- Le nom fait **12 caractères maximum**.
- Tu deviens automatiquement **Leader** 👑, et toute la map est prévenue qu'une nouvelle faction est née.

Juste après la création, le jeu te rappelle les bases :
- `/f menu` — gérer ta faction
- `/f claim` — revendiquer le chunk où tu es
- `/f sethome` — définir le point de réapparition de ta base
- `/f chest` — ouvrir le coffre de faction (sur un terrain à toi)

---

## 🤝 Rejoindre une faction

1. Un **Officier** ou le **Leader** d'une faction tape `/f invite TonPseudo`.
2. Tu reçois une invitation en chat.
3. Tu acceptes avec :
   ```
   /f join <nom de la faction>
   ```
4. Tu entres au grade de **Recrue**.

> ⚠️ Pas d'invitation = pas d'entrée. Il n'y a pas de système de candidature : il faut qu'on t'invite.

---

## 🚪 Quitter une faction

```
/f leave
```

- Tu quittes immédiatement, tes coéquipiers en ligne sont prévenus.
- ❌ **Un Leader ne peut pas partir.** Il doit d'abord transmettre le commandement (`/f promote` jusqu'à passer le rôle) ou dissoudre la faction avec `/f disband`.

---

## 🎖️ Les grades

OpenWar utilise **4 grades**, du plus bas au plus haut :

| Grade | Couleur en jeu | Rôle |
|---|---|---|
| 🔹 **Recrue** | Gris foncé | Nouveau membre, droits limités |
| 🔸 **Membre** | Bleu clair | Membre de confiance |
| ⭐ **Officier** | Doré | Bras droit : peut inviter, claim, gérer |
| 👑 **Leader** | Rouge | Chef de la faction, contrôle total |

### Promouvoir / Rétrograder

```
/f promote <joueur>      → monte le joueur d'un grade
/f demote <joueur>       → descend le joueur d'un grade
```

- Tu ne peux agir que sur des joueurs **de grade inférieur au tien**.
- Si tu promeus quelqu'un jusqu'au rang de **Leader**, **tu lui cèdes le commandement** et tu redeviens Officier.

> 🔐 Ce que chaque grade a le **droit** de faire (construire, ouvrir les coffres, inviter, claim…) est entièrement réglable par le Leader. Voir **[Permissions de faction](Permissions-de-faction)**.

---

## 🖥️ Le menu de faction — `/f menu`

La commande `/f menu` ouvre le **tableau de bord** de ta faction. On y trouve :

- Le **nom**, la **description** et le **niveau** de la faction (avec la barre d'XP vers le niveau suivant)
- La carte du **Leader** (skin + niveau)
- Des stats : **Territoire** (chunks), **Alliés**, **Points de raid**, **Team Kill** ON/OFF
- 3 boutons qui ouvrent d'autres écrans :
  - **PERMISSIONS** → réglages des droits par grade *(Leader)*
  - **UPGRADE** → les améliorations/perks de faction
  - **LEADERBOARD** → le classement des factions

> 💡 **PERMISSIONS**, **UPGRADE** et **LEADERBOARD** s'ouvrent **uniquement depuis ce menu** (ce ne sont pas des commandes à taper).

> 📸 **Capture à ajouter** — _Le menu `/f menu` ouvert._
> `images/screens/faction-menu.png`

---

## 🔼 Améliorations de faction (Perks)

Le bouton **UPGRADE** du menu ouvre les **perks** de ta faction. Bonne nouvelle : ils **se débloquent et s'améliorent tout seuls** à mesure que ta faction **monte de niveau** — il n'y a rien à acheter.

| Perk | Ce que ça améliore | Paliers |
|---|---|---|
| 📦 **Coffre de faction** | Slots du coffre commun (`/f chest`) | 8 → 11 → 17 → 23 → 27 |
| 💜 **Boost d'XP** | Gain d'XP de faction accéléré | +0 % → +10 → +15 → +20 → +25 → +30 → **+50 %** |
| 🟩 **Claims** | Territoire max revendiquable | 8 → 16 → 24 → 32 → 38 → **48 chunks** |
| ☢️ **Nukes** | Débloque les armes nucléaires (Little Boy, obus & ogive nucléaires) | Verrouillé → **Débloqué au niveau 20** |

> 💡 Comment gagner de l'XP de faction ? Notamment en **capturant le Building** en [Warzone](Warzone) (+120 XP/min).

---

## 💥 Raid Points (RP)

Les **Raid Points** sont la **ressource de guerre** de ta faction (affichée dans `/f menu`, carte **RAID PTS**). Ils servent à **utiliser des explosifs** : bombes, nukes, missiles, grenades offensives, obus destructeurs.

| Règle | Détail |
|---|---|
| 🔢 **Réserve max** | Faible au début, **augmente avec le niveau de faction** |
| ♻️ **Régénération** | Tes RP **remontent tout seuls** avec le temps (un par un) |
| 💸 **Dépense** | Chaque explosif **coûte des RP** au déclenchement (coût selon l'explosif) |
| 🚫 **Sans faction** | Impossible de détoner un explosif offensif |
| ☢️ **Nukes** | Exigent en plus le **niveau de faction 20** (perk Nukes) |

> 💡 En clair : **tu ne peux pas spammer les nukes**. Il faut accumuler des Raid Points (du temps + un bon niveau de faction) pour frapper fort. Détails côté explosifs : [HBM](Mod-HBM).

---

## 🛠️ Gérer sa faction au quotidien

| Action | Commande | Qui peut ? |
|---|---|---|
| Renommer la faction | `/f name <nom>` | Permission *Renommer* |
| Changer la description | `/f desc <texte>` | Permission *Renommer* |
| Coffre commun | `/f chest` | Permission *Coffre* (sur ton terrain) |
| Activer le chat de faction | `/f chat` | Tout membre |
| Autoriser les coups entre membres | `/f tk` | 👑 Leader |
| S'allier à une faction | `/f ally <faction>` | Permission *Diplomatie* |
| Rompre une alliance | `/f unally <faction>` | Permission *Diplomatie* |
| Dissoudre la faction | `/f disband` | 👑 Leader |

**Chat de faction** (`/f chat`) : une fois activé, tout ce que tu écris part **uniquement** à tes coéquipiers. Retape `/f chat` pour revenir au chat global.

**Team Kill** (`/f tk`) : quand c'est **ON**, les membres peuvent se blesser entre eux (entraînement, accidents…) ; **OFF**, vous êtes invulnérables entre coéquipiers.

**Alliés** (`/f ally`) : une alliance demande l'accord des deux factions (l'une propose, l'autre accepte avec la même commande). Les alliés ne peuvent pas se taper dessus (hors Warzone).

---

## 🏰 Territoire, coffre & maison

- **Revendiquer du terrain** : `/f claim` (et la carte interactive `/f claim menu`) → tout est détaillé dans **[Territoire & Claim](Territoire-et-Claim)**.
- **Coffre de faction** : `/f chest`, accessible sur un chunk de ta faction (stockage commun).
- **Maison de faction** : `/f sethome` pose le point de réapparition de la base (sur ton territoire).

### 🚫 « /f home » est désactivé — c'est voulu

La téléportation à la base (`/f home`) a été **retirée volontairement** pour le réalisme :

> *Moins de téléportation = plus de trajets en véhicule, donc plus de combats. La map n'est pas assez grande pour justifier la téléportation. Ça force aussi à construire une vraie entrée vers sa base et à rester en surface — un gameplay plus réaliste.*

---

## 📋 Toutes les commandes de faction

> Alias : `/f` = `/faction`

| Commande | Effet | Accès |
|---|---|---|
| `/f create <nom>` | Créer une faction | Sans faction |
| `/f join <faction>` | Rejoindre (après invitation) | Invité |
| `/f leave` | Quitter sa faction | Sauf Leader |
| `/f disband` | Dissoudre la faction | 👑 Leader |
| `/f invite <joueur>` | Inviter un joueur | Perm. *Inviter* |
| `/f kick <joueur>` | Exclure un membre | Perm. *Exclure* |
| `/f promote <joueur>` | Promouvoir | Grade supérieur |
| `/f demote <joueur>` | Rétrograder | Perm. *Grades* |
| `/f menu` | Tableau de bord | Membre |
| `/f info [faction]` | Infos d'une faction | Tous |
| `/f list` | Liste des factions | Tous |
| `/f name <nom>` | Renommer | Perm. *Renommer* |
| `/f desc <texte>` | Description | Perm. *Renommer* |
| `/f chest` | Coffre de faction | Perm. *Coffre* |
| `/f shop` | Boutique de faction | Membre |
| `/f ally <faction>` | Proposer/accepter une alliance | Perm. *Diplomatie* |
| `/f unally <faction>` | Rompre une alliance | Perm. *Diplomatie* |
| `/f tk` | Team Kill ON/OFF | 👑 Leader |
| `/f chat` | Chat de faction ON/OFF | Membre |
| `/f claim` | Revendiquer le chunk actuel | Perm. *Claim* |
| `/f claim menu` | Ouvrir la carte des claims | Perm. *Claim* |
| `/f unclaim` | Abandonner le chunk actuel | Perm. *Claim* |
| `/f claimauto` | Claim automatique en marchant | Perm. *Claim* |
| `/f border` | Afficher la barrière du territoire | Membre |
| `/f sethome` | Définir la maison de faction | Perm. *Maison* |
| `/f home` | ~~Téléportation base~~ | ❌ Désactivé |

---

➡️ La suite : **[Permissions de faction](Permissions-de-faction)** · **[Territoire & Claim](Territoire-et-Claim)** · **[Warzone](Warzone)**
