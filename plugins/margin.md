# Margin

[Installation](../README.md#installation) · `/margin`

Open `/margin` to choose **Bars**, **Numbers** or **Warnings**. Set **Show up to** to limit how early a mechanic appears.

## Read the party list

The white line shows estimated HP after the next hit. For a series of hits, small ticks mark each hit and the thin line ends at the final estimate. An aqua marker includes the next tick of a bleed or other damage over time.

Amber means a high roll could kill. Red means a typical hit could kill. A value like `+8.2k` means about 8,200 more shielding would cover a high roll. Estimates change with targets, shields and remaining cooldown durations.

## Try a hit

Outside combat, use `/margin preview fru` and choose Akh Morn. Change **Players sharing** or toggle cooldowns to see who needs a shield. You can also try `top`, `dsr` or `dmu`.

## Review a recording

Open `/margin` during Duty Recorder playback or afterward. Search for an attack and compare **2.5s before** with **Last estimate**. **Damage** shows the forecast alongside recorded damage after shields. Rows use job and party slot.
