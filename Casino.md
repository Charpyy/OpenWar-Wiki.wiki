# 🎰 Casino
> 🌐 **Français** · [English](Casino-EN)

Le casino te permet de **parier ton argent** sur deux jeux : la **machine à sous** et la **roulette**. Tu mises depuis ton **solde bancaire** ([Argent & Banque](Argent-et-Banque)), et tes gains/pertes y sont directement appliqués.

> 🎲 Les résultats sont tirés **côté serveur** (impossible à tricher), et l'animation se termine **avant** d'annoncer le résultat — pour le suspense.

---

## ▶️ Où trouver le casino

Le casino se trouve **au spawn**. Fais un **clic droit** sur la **borne du casino** (un ordinateur) pour l'ouvrir, avec ses **2 onglets** : `MACHINE À SOUS` et `ROULETTE`.

Pour parier :
1. Règle ta **mise** avec les boutons (`+10`, `+100`, `+1K`, `+10K`, `MAX`, `C` pour remettre à zéro).
2. *(Roulette uniquement)* choisis ton type de pari.
3. Clique sur **LANCER**.

> 📸 **Capture à ajouter** — _La fenêtre du casino (onglet Machine à sous)._
> `images/screens/casino.png`

---

## 🎰 Machine à sous

3 rouleaux, **6 symboles**. Plus un symbole est rare, plus il rapporte.

### Règles

- **3 symboles identiques** → tu gagnes le **jackpot du symbole** (voir tableau).
- Sinon, l'**Or** sert de symbole bonus :
  - **2 Or** sur les 3 rouleaux → **×2** ta mise
  - **1 Or** sur les 3 rouleaux → **×0,5** (la moitié de ta mise est rendue)
- Sinon → **perdu**.

### Tableau des gains (3 identiques)

| Symbole | Gain | Fréquence d'apparition |
|---|---|---|
| 🍎 Pomme | **×6** | 30 % |
| 🥕 Carotte | **×8** | 26 % |
| 🪙 Or | **×22** | 20 % |
| 💚 Émeraude | **×35** | 12 % |
| 💎 Diamant | **×70** | 8 % |
| ⭐ Étoile | **×140** | 4 % |

> 💡 L'Or apparaît souvent (~1 tour sur 2 contient au moins un Or), ce qui rend les **petits gains fréquents**. Sur la durée, la machine reverse environ **97 %** des mises — la maison garde ~3 %. Autrement dit : sympa pour jouer, mais on ne devient pas riche avec. 😉
>
> Mise maximale : très élevée (plafond technique de 15 000 000).

---

## 🎡 Roulette (européenne, 0–36)

### Les paris

| Pari | Ce que tu gagnes |
|---|---|
| 🔴 **Rouge** / ⚫ **Noir** | **×2** |
| **Pair** / **Impair** | **×2** |
| **Manque** (1–18) / **Passe** (19–36) | **×2** |
| 🎯 **Plein** (un numéro précis 0–36) | **×36** |

### À savoir

- Le **0** fait **perdre tous les paris simples** (rouge, noir, pair, impair, manque, passe). C'est l'avantage de la maison.
- Le **Plein** (parier sur un numéro exact) est risqué mais paie **×36**.
- **Mise maximale roulette : 8 000 $** — volontairement basse pour empêcher la martingale (doubler sans fin sur rouge/noir).

---

## 🏆 Gains, pertes et annonces

| Résultat | Message en jeu |
|---|---|
| Gagné | 🟢 `Gagné $montant` |
| Moitié rendue (1 Or) | 🟡 `Moitié rendue $montant` |
| Perdu | 🔴 `Perdu $montant` |

🎉 **Gros gain** : si tu remportes **au moins 3× ta mise**, ton exploit est **annoncé à tout le serveur** !

➡️ Voir aussi : [Argent & Banque](Argent-et-Banque) · [Les Clés](Cles)
