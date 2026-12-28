# Variance

[Installation](../README.md#installation) · `/variance`

A score of 50 is about average. Higher scores mean better rolls for the attacks you landed. **Overall** accounts for both critical and direct hits.

## Connect ACT

Run [ACT](https://advancedcombattracker.com/), the [FFXIV ACT plugin](https://github.com/ravahn/FFXIV_ACT_Plugin) and [OverlayPlugin](https://overlayplugin.github.io/OverlayPlugin/) on the same PC as the game.

1. In ACT, open **Plugins → OverlayPlugin → WSServer**. Set the address to `127.0.0.1`, turn off SSL and start the server.
2. Open `/variance` and select **Settings**. Enter the same port as ACT (default `10501`), click **Apply** and enable **PvE scoring**.
3. Switch to **Results** to see your score during a pull.

## Party scores

Variance reads your stats automatically. To score other players, examine them individually or click **Fetch party stats** before pulling. Fetching stops when combat begins. Examine a player again if they change gear or food.

## Read a result

Select an encounter, a player and an attack to see each roll. Hover over a dash to find out why a score is missing.

**Hits counted / total** shows how many hits went into the score. Variance covers all 21 standard combat jobs and their base classes at levels 1–100, including synced duties. It counts direct damage and supported pet attacks. Damage over time and hits with missing data are skipped.

## Fight history

**Save fight history** keeps the last 30 fights on this PC, including player names, worlds and individual hits. Turn it off to see live results without saving new fights. **Clear display** keeps saved fights. Choose **Delete fight** or **Delete all** and confirm to remove saved results.

Turning off **PvE scoring** disconnects ACT and pauses party inspections. Scoring also pauses in PvP and while logged out.
