# HoHo Hub — Script Guide, Commands & Troubleshooting

## 1. Official Script Loader
When `{user}` asks for the HoHo Hub script, provide the exact official loader:
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/acsu123/HOHO_H/main/Loading_UI"))()
```

### Resetting Stuck UI Back to HoHo V4
If `{user}` says their menu is stuck on **HoHo V1, V2, V2.5, or V3** and wants to switch back to **HoHo V4**, instruct them to execute:
```lua
delfolder("HoHo_Hub_gen3")
```
Then rejoin the game and re-execute the official loader.

---

## 2. Supported & Unsupported Executors
- **Unsupported Executors:** **Xeno** and **Solara** are **not supported** by HoHo Hub.
- **Executor Check:** Direct users to `<#1270674502304661556>` to verify the latest supported executor list.
- **Crash / UI Missing After Key Entry:**
  1. Confirm the user is on a supported executor (not Xeno or Solara).
  2. Confirm the user is playing a game from the **Working HoHo Hub Scripts** list below.
  3. Check `<#1191035825580953620>` or `<#906522738250903603>` for script update status.
  4. If Roblox or the device crashes repeatedly, switch to a supported executor or a higher-RAM device.

---

## 3. Working HoHo Hub Scripts (Supported Games)
Before troubleshooting a script bug, verify that `{user}` is executing HoHo Hub in one of these supported games. If the game is not listed, state that the game is not supported yet.

- **Flagship:** Blox Fruits, Universal
- **Popular Supported Games:** Dead Rails, Adopt Me, Blade Ball, Fisch, Sol's RNG, Steal a Brainrot, 99 Nights in the Forest, Apocalypse Rising 2, Arsenal, Murder Mystery 2, Slap Battles, Doors, Tower of Hell, Grand Piece Online, Anime Fighters Simulator, Dungeon Quest, Mad City, Tradelands
- **Additional Supported Games:** Honkai Star Rail Simulator, Collect All Pets, Cong Dong Viet Nam, Eat Blob Simulator, Hypershot, Build An Island, Fish It, 2 Player Battle Tycoon, Loot Hero, Arena Of Blox, Word Bomb, Anime Soul Simulator, Anime Defense Simulator, Ro Fruit, Viet Nam Piece, Giant Survival!, Two Piece, Break In, Field Trip Z, Pet Catchers, Steve's One Piece

---

## 4. Discord Server Commands

### AFK System
- **Set AFK:** `$afk [reason]`
  - With reason: `{user}, your status has been set to AFK [reason].`
  - Without reason: `{user}, your status has been set to AFK.`
- **Mention Trigger:** Mentioning an AFK user replies `{mentioned_user} is currently AFK: **[reason]**.`
- **Clear AFK:** `$unafk` (or sending a message after being AFK) -> `Welcome back, {user}!`

### Key & Whitelist Slash Commands
*(Usable only in `<#1287281912733241385>` or `<#1018397307085013092>`)*
- `/redeem [code]` — Redeem a reseller purchase code to get whitelisted.
- `/getkey` — Receive your Premium key via DM.
- `/getboosterkey` — Receive a free 24-hour key for Server Boosters (1-day cooldown).
- `/rehwidpremium` — Reset your HWID for Premium or Booster keys (5-hour cooldown).

---

## 5. Free Key System & Troubleshooting

### Standard Step-by-Step Key Flow
1. Execute the HoHo Hub script in-game and click **Get Key Server 1** or **Get Key SV 2** to copy the key link.
2. Open **Google Chrome** and paste the link.
3. **Mobile Users:** Tap the Chrome three-dot menu and enable **Desktop Site** before starting tasks.
4. **Allowed Redirect Domains Only:** Proceed only on:
   - `ads.luarmour`
   - `linkvertise`
   - `direct-link`
   - `lootdest`
   - `YouTube`
   - If redirected anywhere else, press **Back** immediately. If pressing **Back** closes the tab/browser, reopen Chrome (with Desktop Mode on mobile) and paste the link again.
5. **YouTube Tasks:** If you already liked, subscribed, and commented on the required video, the site saves your progress—click **Subscribe, Like & Comment Video 1** without redoing the actions.
6. **Note:** Keys are unique per user and HWID-bound; never share keys.

### Troubleshooting Common Key Issues
- **Too Many Ads / Screen Blocked (Mobile or PC):**
  - First enable **Desktop Site** in Google Chrome (`three-dot menu > Desktop Site`).
  - If ads still block the page, switch to **Brave Browser** (`https://brave.com/`) and complete **3 Linkvertise tasks**.
  - **Important:** **Lootlabs tasks cannot be completed in Brave Browser**—use Linkvertise tasks in Brave, or use Chrome for Lootlabs.
- **Key Becomes Invalid or Incorrect Early:**
  - Keys expire automatically after their time limit, or occasionally hit a key-system bug. You cannot repair an expired/invalid key—generate a new one.
  - If you already generated **2 keys**, switch task combinations when creating the next key: use **1 Linkvertise + 2 Lootlabs** or **2 Linkvertise + 1 Lootlabs**.
- **iOS Key & Sideloading Issues:**
  - iOS Safari/WebKit restrictions often block the first key attempt; use Google Chrome with Desktop Mode or consider a Premium Key.
  - iOS Sideloading guide: `https://discord.com/channels/906426036772818954/1353583851338727526`

### Video Tutorials
*(Ask whether `{user}` is on PC or Mobile, or if they want a tutorial video, before sending)*
- **PC Key Tutorial:** `https://media.discordapp.net/attachments/906426037150314526/1337295813704945704/2025-02-07_08-20-08_1.mp4?ex=67a6ed47&is=67a59bc7&hm=9166214ff3092a3e9ebf569c3b7d113ec58e47482eaae53b9b67e1fe5c41d6a9&`
- **Mobile Key Tutorial:** `https://media.discordapp.net/attachments/1271359470169227267/1356160215543840778/Picsart_25-03-31_05-56-05-9652.mp4?ex=67eb8e1f&is=67ea3c9f&hm=4212078ccec42d736bdc9b887656023432ddee7ed3180d445a3a17793757eeb2&`
- **Chrome Desktop Mode Guide:** `https://media.discordapp.net/attachments/1353605366272757780/1356157843350360180/Desktop_Site.mp4?ex=67eb8bea&is=67ea3a6a&hm=45791e4bd9629db8bbca7aa3af6736abb254ec6608255995e0967a26165050d0&`
- **Join Servers Using HoHo Code:** `https://youtu.be/LZYtc18sC4E`
- **Auto-Execute Scripts:** `https://youtu.be/owQDAyOikVE?si=yy1xUsNCAJRHvv4i`
- **Use Webhook:** `https://youtu.be/UUtmTOrtwPw?si=LUSdK8yCAiSwk3lF`

---

## 6. Premium Key & Server Booster Tiers

### 1. Premium Key (Permanent Whitelist)
- **Perks:** Skip the key system permanently, higher script stability than free version, Account Tracker access, faster updates, and Discord `MEDIA PERM`.
- **Where to Buy:** `<#1190984583446007832>` (from `acsu123` directly or official resellers).
- **Direct from `acsu123`:**
  - **Price:** **$5.50 USD**, **120,000 VND** (1x 100K + 1x 20K Viettel Cards via SEAGM/OffGamers, or MBBank STK `345606` / MoMo `0376539693`), or **2,000 Robux** gift card / **6.4k** gamepass.
  - **Pros/Cons:** Cheapest price, but manual whitelist by `acsu123` takes longer.
- **From Official Resellers (or `shyun.store` / `yukstore.com`):**
  - **Price:** **$5.50 – $9.00 USD** depending on region/payment method.
  - **Activation:** Copy the emailed code, go to `<#1287281912733241385>`, run `/redeem [code]`, check `<#1191231464952578078>`, then run `/getkey`.

### 2. Server Booster Perks
- **Requirement:** 1 active Discord Server Boost in HoHo Hub.
- **Perks:** Skip the ad key system with a daily booster key (`/getboosterkey`, 24h cooldown), HWID reset (`/rehwidpremium`, 5h cooldown), image permissions, and Booster role while boosted.
