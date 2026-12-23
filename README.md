# Revolut for GTA VI

[**Download v0.2 ZIP**](https://github.com/maintress/Revolut-GTA6/releases/download/v0.2/Revolut-PhoneKit-v0.2.zip) · [Release notes](https://github.com/maintress/Revolut-GTA6/releases/tag/v0.2)

Experimental single-player Phone Kit app with two-way BuckMe transfers, three savings vaults, goals, account statistics, five cosmetic tiers and an optional HUD.

**Back up your save first.** Transfers and savings were tested with simulated data. Save persistence and HUD placement need in-game verification.

1. Install VISE with Luau support and the complete Phone Kit separately. Development targets are VODKA 1.0.2.1, VISE 0.9.7 and Phone Kit 0.3.0.
2. Use the download link above. The Code menu only downloads the repository README.
3. Close the game and extract the contents directly into `vodka-win64/scripts/`. Merge phone_kit folders and replace only older Revolut files.
4. Enable VISE, vise-luau.asi, phone-kit.asi, phone_kit_runtime.luau and Revolut.luau. Disable the old RevolutBuckMe.luau rename test. RevolutHUD.luau is optional.
5. Open Revolut on the phone and test $1 each way. Check both balances. If verification fails, reload your backup.

F9 toggles the HUD. Hold F9 and use arrow keys to move it. The HUD includes vault savings. Statistics begin with v0.2.

Unofficial fan project using in-game currency only. Unaffiliated with Revolut or Rockstar Games.
