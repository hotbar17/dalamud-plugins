# Recut

[Installation](../README.md#installation) · `/recut`

Recut saves anonymized copies of Duty Recorder files. You can keep the whole recording, a single pull or just its opening seconds.

Open Duty Recorder or type `/recut`. Search by title or filter by duty. Double-click a title to rename it, then press **Enter** to save or **Escape** to cancel.

## Keep the last pull

1. Click **Anonymize** and select a recording.
2. Under **Range**, choose **Last pull** or **First 90s of last pull**.
3. Pick a preset under **Privacy**. Open **Checklist** to change individual options.
4. Click **Anonymize and add to ARR**. The new copy shows jobs instead of character names.

For another pull, enter its number under **Range**. Set **Seconds** to the length you want from the start of that pull, or leave it at zero to keep the whole attempt.

Recut writes one new recording to ARR’s `autorenamed` folder. The original stays in place.

Movement may reveal the recorder. Someone with public combat logs may still match the party by its actions and timing. Changing those events can affect plugins that rely on them.

## Play a recording from an earlier patch

Select **Convert**, choose a recording and click **Convert and add to ARR**. Refresh [A Realm Recorded](https://github.com/UnknownX7/ARealmRecorded) to play the copy. Recut keeps your original.

Recut searches the same folders as ARR. Turn on **Include other folders** to search the rest of the replay directory or use **Open...** to pick a file.

Requires Dalamud API 15 and FFXIV Windows build `2026.11.25.0000.0000`. Support varies by patch and duty.
