# 💵 Argent & Banque
> 🌐 **Français** · [English](Argent-et-Banque-EN)

Sur OpenWar, l'argent existe sous **deux formes** :

| Forme | Description |
|---|---|
| 🧾 **Billets** *(item « Argent »)* | De l'argent **physique**, dans ton inventaire. Ça se vole, ça se perd à la mort. |
| 🏦 **Solde bancaire** | De l'argent **en sécurité** sur ton compte, utilisé pour le [Casino](Casino), les `/pay`, etc. |

> 💡 L'idée : tu **récupères des billets** (dans les [Caisses](Caisses), en vendant à un [Trader](Trader)…), puis tu les **déposes à la banque** pour les sécuriser et les dépenser.

---

## 🏦 Où trouver la banque

La banque se trouve **au spawn**. Fais un **clic droit** sur le **terminal de la banque** pour ouvrir la fenêtre `BANQUE` :

- Ton **solde** est affiché en haut.
- Bouton **TOUT DÉPOSER** : transforme **tous les billets** de ton inventaire en solde bancaire.
- Section **RETIRER** : reprends ton argent sous forme de billets.

> 📸 **Capture à ajouter** — _La fenêtre de la banque (solde + dépôt + retrait)._
> `images/screens/banque.png`

### Déposer / Retirer

| Action | Comment |
|---|---|
| **Tout déposer** | Clique sur **TOUT DÉPOSER** |
| **Retirer 1 billet** | **Clic** sur une coupure |
| **Retirer 8 billets** | **Maj + clic** sur une coupure |

Chaque bouton de retrait correspond à une **coupure** (une valeur de billet), des plus petites aux plus grosses.

---

## ⌨️ Commandes d'argent

| Commande | Alias | Effet |
|---|---|---|
| `/balance [joueur]` | `/bal`, `/money` | Voir ton solde (ou celui d'un autre joueur) |
| `/pay <joueur> <montant>` | — | Virer de l'argent à un joueur (de **compte à compte**) |

> 💸 `/pay` transfère depuis ton **solde bancaire** vers celui du destinataire — pas besoin d'échanger des billets en main. Tu ne peux pas te payer toi-même, et il te faut le solde suffisant.

### 🛠️ Commandes admin

| Commande | Effet |
|---|---|
| `/eco give <joueur> <montant>` | Donner de l'argent |
| `/eco take <joueur> <montant>` | Retirer de l'argent |
| `/eco set <joueur> <montant>` | Fixer le solde exact |
| `/eco reset <joueur>` | Remettre le solde à 0 |

---

## 💬 Messages en jeu

| Situation | Message |
|---|---|
| Dépôt réussi | 🟢 `Déposé $montant` |
| Retrait réussi | 🟢 `Retiré Nx $montant` |
| Rien à déposer | ⚪ `Aucun billet à déposer.` |
| Pas assez d'argent | 🔴 `Solde insuffisant.` |

➡️ Voir aussi : [Casino](Casino) · [Caisses](Caisses) · [Trader](Trader) · [Boutique de faction](Boutique-de-faction)
