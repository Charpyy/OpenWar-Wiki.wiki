# ⚔️ Factions
> 🌐 [Français](Factions) · **English**

A **faction** is your team on OpenWar: a group of players who share a **territory**, a **common chest**, **ranks** and **allies**. It's the heart of the server — without a faction, you have neither a protected base nor access to team features.

> 📄 Related pages: **[Faction Permissions](Permissions-de-faction-EN)** · **[Territory & Claim](Territoire-et-Claim-EN)** · **[Warzone](Warzone-EN)** · **[Faction Shop](Boutique-de-faction-EN)**

---

## 🆕 Creating a faction

```
/f create <name>
```

- You must **not already** be in a faction.
- The name is **12 characters maximum**.
- You automatically become **Leader** 👑, and the whole map is notified that a new faction has been born.

Right after creation, the game reminds you of the basics:
- `/f menu` — manage your faction
- `/f claim` — claim the chunk you're standing on
- `/f sethome` — set your base's respawn point
- `/f chest` — open the faction chest (on land you own)

---

## 🤝 Joining a faction

1. An **Officer** or the **Leader** of a faction types `/f invite YourName`.
2. You get an invitation in chat.
3. You accept with:
   ```
   /f join <faction name>
   ```
4. You join at the **Recruit** rank.

> ⚠️ No invitation = no entry. There's no application system: someone has to invite you.

---

## 🚪 Leaving a faction

```
/f leave
```

- You leave immediately, and your online teammates are notified.
- ❌ **A Leader can't leave.** They must first hand over command (`/f promote` until they pass on the role) or disband the faction with `/f disband`.

---

## 🎖️ The ranks

OpenWar uses **4 ranks**, from lowest to highest:

| Rank | In-game color | Role |
|---|---|---|
| 🔹 **Recruit** | Dark gray | New member, limited rights |
| 🔸 **Member** | Light blue | Trusted member |
| ⭐ **Officer** | Gold | Right hand: can invite, claim, manage |
| 👑 **Leader** | Red | Faction chief, full control |

### Promote / Demote

```
/f promote <player>      → moves the player up one rank
/f demote <player>       → moves the player down one rank
```

- You can only act on players **of a rank lower than yours**.
- If you promote someone all the way to **Leader**, **you hand over command** and drop back down to Officer.

> 🔐 What each rank is **allowed** to do (build, open chests, invite, claim…) is fully adjustable by the Leader. See **[Faction Permissions](Permissions-de-faction-EN)**.

---

## 🖥️ The faction menu — `/f menu`

The `/f menu` command opens your faction's **dashboard**. There you'll find:

- The faction's **name**, **description** and **level** (with the XP bar toward the next level)
- The **Leader**'s card (skin + level)
- Stats: **Territory** (chunks), **Allies**, **Raid Points**, **Team Kill** ON/OFF
- 3 buttons that open other screens:
  - **PERMISSIONS** → per-rank rights settings *(Leader)*
  - **UPGRADE** → faction upgrades/perks
  - **LEADERBOARD** → the faction rankings

> 💡 **PERMISSIONS**, **UPGRADE** and **LEADERBOARD** open **only from this menu** (they're not commands you type).

> 📸 **Screenshot to add** — _The `/f menu` opened._
> `images/screens/faction-menu.png`

---

## 🔼 Faction upgrades (Perks)

The menu's **UPGRADE** button opens your faction's **perks**. Good news: they **unlock and improve on their own** as your faction **levels up** — there's nothing to buy.

| Perk | What it improves | Tiers |
|---|---|---|
| 📦 **Faction Chest** | Slots in the common chest (`/f chest`) | 8 → 11 → 17 → 23 → 27 |
| 💜 **XP Boost** | Faster faction XP gain | +0 % → +10 → +15 → +20 → +25 → +30 → **+50 %** |
| 🟩 **Claims** | Max claimable territory | 8 → 16 → 24 → 32 → 38 → **48 chunks** |
| ☢️ **Nukes** | Unlocks nuclear weapons (Little Boy, nuclear shells & warhead) | Locked → **Unlocked at level 20** |

> 💡 How do you earn faction XP? In particular by **capturing the Building** in the [Warzone](Warzone-EN) (+120 XP/min).

---

## 💥 Raid Points (RP)

**Raid Points** are your faction's **war resource** (shown in `/f menu`, the **RAID PTS** card). They're used to **fire explosives**: bombs, nukes, missiles, offensive grenades, destructive shells.

| Rule | Detail |
|---|---|
| 🔢 **Max reserve** | Low at the start, **grows with faction level** |
| ♻️ **Regeneration** | Your RP **come back on their own** over time (one by one) |
| 💸 **Spending** | Each explosive **costs RP** when triggered (cost depends on the explosive) |
| 🚫 **No faction** | You can't detonate an offensive explosive |
| ☢️ **Nukes** | Additionally require **faction level 20** (Nukes perk) |

> 💡 In short: **you can't spam nukes**. You have to stockpile Raid Points (time + a good faction level) to strike hard. Explosive details on the [HBM](Mod-HBM-EN) side.

---

## 🛠️ Running your faction day to day

| Action | Command | Who can? |
|---|---|---|
| Rename the faction | `/f name <name>` | *Rename* permission |
| Change the description | `/f desc <text>` | *Rename* permission |
| Common chest | `/f chest` | *Chest* permission (on your land) |
| Toggle faction chat | `/f chat` | Any member |
| Allow hits between members | `/f tk` | 👑 Leader |
| Ally with a faction | `/f ally <faction>` | *Diplomacy* permission |
| Break an alliance | `/f unally <faction>` | *Diplomacy* permission |
| Disband the faction | `/f disband` | 👑 Leader |

**Faction chat** (`/f chat`): once enabled, everything you type goes **only** to your teammates. Type `/f chat` again to return to global chat.

**Team Kill** (`/f tk`): when it's **ON**, members can hurt each other (training, accidents…); **OFF**, you're invulnerable to your teammates.

**Allies** (`/f ally`): an alliance needs both factions to agree (one proposes, the other accepts with the same command). Allies can't hit each other (outside the Warzone).

---

## 🏰 Territory, chest & home

- **Claiming land**: `/f claim` (and the interactive map `/f claim menu`) → it's all detailed in **[Territory & Claim](Territoire-et-Claim-EN)**.
- **Faction Chest**: `/f chest`, accessible on a chunk owned by your faction (shared storage).
- **Faction Home**: `/f sethome` sets the base's respawn point (on your territory).

### 🚫 "/f home" is disabled — on purpose

Teleporting back to base (`/f home`) was **deliberately removed** for realism:

> *Less teleportation = more vehicle trips, and therefore more combat. The map isn't big enough to justify teleportation. It also forces you to build a real entrance to your base and to stay aboveground — more realistic gameplay.*

---

## 📋 All faction commands

> Alias: `/f` = `/faction`

| Command | Effect | Access |
|---|---|---|
| `/f create <name>` | Create a faction | No faction |
| `/f join <faction>` | Join (after an invitation) | Invited |
| `/f leave` | Leave your faction | Except Leader |
| `/f disband` | Disband the faction | 👑 Leader |
| `/f invite <player>` | Invite a player | *Invite* perm. |
| `/f kick <player>` | Kick a member | *Kick* perm. |
| `/f promote <player>` | Promote | Higher rank |
| `/f demote <player>` | Demote | *Ranks* perm. |
| `/f menu` | Dashboard | Member |
| `/f info [faction]` | A faction's info | Everyone |
| `/f list` | List of factions | Everyone |
| `/f name <name>` | Rename | *Rename* perm. |
| `/f desc <text>` | Description | *Rename* perm. |
| `/f chest` | Faction chest | *Chest* perm. |
| `/f shop` | Faction shop | Member |
| `/f ally <faction>` | Propose/accept an alliance | *Diplomacy* perm. |
| `/f unally <faction>` | Break an alliance | *Diplomacy* perm. |
| `/f tk` | Team Kill ON/OFF | 👑 Leader |
| `/f chat` | Faction chat ON/OFF | Member |
| `/f claim` | Claim the current chunk | *Claim* perm. |
| `/f claim menu` | Open the claims map | *Claim* perm. |
| `/f unclaim` | Give up the current chunk | *Claim* perm. |
| `/f claimauto` | Auto-claim while walking | *Claim* perm. |
| `/f border` | Show the territory barrier | Member |
| `/f sethome` | Set the faction home | *Home* perm. |
| `/f home` | ~~Teleport to base~~ | ❌ Disabled |

---

➡️ Up next: **[Faction Permissions](Permissions-de-faction-EN)** · **[Territory & Claim](Territoire-et-Claim-EN)** · **[Warzone](Warzone-EN)**
