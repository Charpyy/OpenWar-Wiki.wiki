# 🗺️ Territoire & Claim
> 🌐 **Français** · [English](Territoire-et-Claim-EN)

**Revendiquer** (claim) du territoire, c'est marquer des **chunks** (zones de 16×16 blocs) comme appartenant à ta faction. Sur un terrain claim, **les étrangers ne peuvent rien faire** : c'est ce qui protège ta base du griefing et du vol.

> ⚠️ On ne peut revendiquer du terrain **que dans le monde Faction** (le monde dédié aux bases). Utilise `/w` pour t'y rendre.

---

## 📍 Revendiquer un chunk

```
/f claim
```

Revendique le **chunk où tu te trouves**. Conditions :

- ✅ Être dans une faction avec la permission **Claim**.
- ✅ Le chunk n'est **pas déjà** revendiqué.
- ✅ Il touche un de tes chunks existants (**règle d'adjacence** — sauf ton tout premier claim).
- ✅ Tu n'as pas atteint ta **limite de claims** (voir plus bas).
- ✅ Le chunk n'est pas **trop proche du spawn** (zone protégée).

> 🧩 **Règle d'adjacence** : chaque nouveau chunk doit être **collé** (par un côté) à ton territoire. Impossible de claim une zone isolée — ça force à bâtir une base d'un seul tenant.

### Claim automatique

```
/f claimauto
```

Active/désactive l'**AutoClaim** : tant que c'est actif, **chaque chunk où tu marches** est revendiqué automatiquement (s'il est valide). Pratique pour tracer une base rapidement.

---

## 🧭 La carte des claims — `/f claim menu`

```
/f claim menu
```

Ouvre une **grille de 15×15 chunks** centrée sur toi *(nécessite au moins 1 claim dans ce monde)*.

| Couleur | Signification |
|---|---|
| 🟩 Vert | Tes chunks |
| 🟦 Bleu | Chunks alliés |
| ⬛ Gris | Terrain libre |
| 🟨 Jaune | Tes chunks en **force-load** |

> 🕵️ **Les claims ennemis sont invisibles** sur la carte : ils apparaissent comme du terrain libre. Tu ne vois que toi et tes alliés.

**Actions dans la carte :**
- **Clic gauche** sur un chunk libre → le revendiquer
- **Clic gauche** sur un de tes chunks → l'abandonner
- **Clic droit** sur un de tes chunks → activer/désactiver le **force-load**

> 📸 **Capture à ajouter** — _La carte des claims (`/f claim menu`)._
> `images/screens/claim-menu.png`

---

## 🔄 Force-load (garder les chunks chargés)

Le **force-load** garde un chunk **actif même quand personne n'est dedans** — tes fermes, machines et systèmes tournent **24h/24**.

- Limite : **4 chunks** force-load par faction.
- Activation : `/f claim menu` → **clic droit** sur un de tes chunks.

---

## 🗑️ Abandonner un chunk — `/f unclaim`

```
/f unclaim
```

Abandonne le chunk où tu te trouves.

> 🧷 **Contiguïté automatique** : si abandonner un chunk **coupe** ta base en deux, la **zone détachée est libérée automatiquement** pour garder ton territoire d'un seul tenant. Le jeu te prévient (« zone déconnectée retirée »).

---

## 🚧 Voir ses frontières — `/f border`

```
/f border
```

Affiche (ou masque) une **barrière lumineuse** tout autour de ton territoire dans le monde courant. Parfait pour visualiser l'étendue exacte de ta base.

---

## 📏 Limite de territoire

Ta limite de chunks **augmente avec le niveau de ta faction** (perk **Claims**, automatique) :

| Palier | Chunks max |
|---|---|
| 1 | 8 |
| 2 | 16 |
| 3 | 24 |
| 4 | 32 |
| 5 | 38 |
| 6 | **48** *(max)* |

➡️ Détails des perks sur la page [Factions](Factions#-améliorations-de-faction-perks).

---

## 🛡️ Que protège un claim ?

Sur un chunk revendiqué, **qui peut faire quoi** dépend des [Permissions de faction](Permissions-de-faction) :

- **Construire** (poser/casser) → permission *Construire*
- **Ouvrir les coffres** → permission *Conteneurs*
- **Leviers, boutons, machines** → permission *Interagir*
- **Portes & trappes** → permission *Portes*

Par défaut, règle ces permissions sur **OFF pour le groupe Neutre** : les étrangers ne pourront **rien** toucher chez toi.

➡️ Voir aussi : [Permissions de faction](Permissions-de-faction) · [Factions](Factions) · [Warzone](Warzone)
