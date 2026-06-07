# 🎰 Casino
> 🌐 [Français](Casino) · **English**

The casino lets you **bet your money** on two games: the **slot machine** and the **roulette**. You bet from your **bank balance** ([Money & Bank](Argent-et-Banque-EN)), and your winnings/losses are applied to it directly.

> 🎲 Results are rolled **server-side** (impossible to cheat), and the animation finishes **before** the result is announced — for the suspense.

---

## ▶️ Where to find the casino

The casino is located **at spawn**. **Right-click** the **casino terminal** (a computer) to open it, with its **2 tabs**: `SLOT MACHINE` and `ROULETTE`.

To place a bet:
1. Set your **bet** with the buttons (`+10`, `+100`, `+1K`, `+10K`, `MAX`, `C` to reset to zero).
2. *(Roulette only)* choose your bet type.
3. Click **SPIN**.

> 📸 **Screenshot to add** — _The casino window (Slot Machine tab)._
> `images/screens/casino.png`

---

## 🎰 Slot Machine

3 reels, **6 symbols**. The rarer a symbol, the more it pays.

### Rules

- **3 matching symbols** → you win the **symbol's jackpot** (see table).
- Otherwise, **Gold** acts as a bonus symbol:
  - **2 Gold** across the 3 reels → **×2** your bet
  - **1 Gold** across the 3 reels → **×0.5** (half your bet is returned)
- Otherwise → **you lose**.

### Payout table (3 matching)

| Symbol | Payout | Appearance rate |
|---|---|---|
| 🍎 Apple | **×6** | 30% |
| 🥕 Carrot | **×8** | 26% |
| 🪙 Gold | **×22** | 20% |
| 💚 Emerald | **×35** | 12% |
| 💎 Diamond | **×70** | 8% |
| ⭐ Star | **×140** | 4% |

> 💡 Gold shows up often (~1 spin out of 2 contains at least one Gold), which makes **small payouts frequent**. Over time, the machine pays back roughly **97%** of bets — the house keeps ~3%. In other words: fun to play, but you won't get rich off it. 😉
>
> Maximum bet: very high (technical cap of 15,000,000).

---

## 🎡 Roulette (European, 0–36)

### The bets

| Bet | What you win |
|---|---|
| 🔴 **Red** / ⚫ **Black** | **×2** |
| **Even** / **Odd** | **×2** |
| **Low** (1–18) / **High** (19–36) | **×2** |
| 🎯 **Straight up** (a specific number 0–36) | **×36** |

### Good to know

- The **0** makes **all even-money bets lose** (red, black, even, odd, low, high). That's the house edge.
- **Straight up** (betting on an exact number) is risky but pays **×36**.
- **Maximum roulette bet: $8,000** — deliberately low to prevent the martingale (endlessly doubling on red/black).

---

## 🏆 Wins, losses and announcements

| Result | In-game message |
|---|---|
| Won | 🟢 `Gagné $amount` |
| Half returned (1 Gold) | 🟡 `Moitié rendue $amount` |
| Lost | 🔴 `Perdu $amount` |

🎉 **Big win**: if you take home **at least 3× your bet**, your feat is **announced to the whole server**!

➡️ See also: [Money & Bank](Argent-et-Banque-EN) · [Keys](Cles-EN)
