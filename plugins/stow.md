# Stow

[Installation](../README.md#installation) · `/stow`

## Make a hotbar button

1. Close Dalamud settings and open `/stow`.
2. Check the entries you want to control together. Use **Hide group** and **Restore group** to try it.
3. Click **Copy macro**, paste it into a user macro and drag it to a hotbar.

```text
/stow toggle
```

Press once to hide the group and again to restore it. Entries that were hidden beforehand stay hidden. The plugins keep running.

## Control a single entry

Use `/stow list` to find the entry’s name or hover over it in Stow to see its shortcuts. If more than one entry matches, use the full name.

| Command | Effect |
| --- | --- |
| `/stow hide <name>` | Hide one entry. |
| `/stow show <name>` | Restore its previous visibility. |
| `/stow toggle <name>` | Switch one entry. |
| `/stow on` | Hide the group. |
| `/stow off` | Restore all entries changed by Stow. |

Before disabling Stow, close Dalamud settings and use **Restore all** or `/stow off`. If the game closes before Stow can restore your layout, it tries again on the next load. Close Dalamud settings to let it finish.
