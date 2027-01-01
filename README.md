![AGOA NFC Writer — aircraft and NFC tag](agoa.png)

# AGOA NFC Writer

[Open the writer](https://averjek-stack.github.io/agoa-nfc-writer/) · [View the source](index.html)

Turn an aircraft marker on a physical board into a shortcut to its AGOA flight information display. Select one of 56 aircraft registrations, write its link to an NFC tag, then tap the marker with a phone to open the corresponding search.

The writer is a single HTML file with a Russian interface. It runs in the browser and uses Web NFC. Access to the destination service is separate.

## Write your first tag

You need Chrome on an NFC-enabled Android phone, NFC switched on and a writable NDEF tag. Use a spare tag for the first test. Writing can replace its existing contents.

1. Open the [HTTPS page](https://averjek-stack.github.io/agoa-nfc-writer/) in Chrome.
2. Under **Выбрать борт**, choose the registration printed on your marker. Check the link preview. For example, selecting **4X-ECA** generates a search for the suffix **eca**.
3. Tap **Записать NFC** and allow NFC access if prompted. Hold one tag against the phone until the writer confirms success.
4. Move the tag away, then scan it separately. Check that the link opens the expected registration search before attaching the tag to the marker.

By default, a successful write selects the next aircraft. Tap **Записать NFC** again for each new tag. If a write fails, the selection stays on the same aircraft so you can retry.

## Keep track of a batch

| Status | What it tells you |
| --- | --- |
| Written | The browser reported a successful write for this registration. The app does not read the tag back or check its physical identity. |
| Password marked | You manually recorded that you set a password elsewhere. The writer cannot set or verify a password. |

If using write protection, configure it separately and check that the link still opens without a password. Then tap **Отметить: пароль установлен**. Avoid permanent locking if you plan to reuse the tag.

The current selection and both sets of marks are stored in this browser's local storage. Export **agoa_nfc_progress.csv** before clearing site data or switching phones. The CSV lists registration, URL, write status and password status. There is no CSV import. Reset clears both sets of marks without changing physical tags.

## Adapt the list

In [index.html](index.html), the `ids` array supplies registration suffixes and the `link` function builds the destination URL. If adapting the writer to another fleet, review the fixed `4X-` display prefix and CSV output too. Test one tag over HTTPS before writing a batch.

Independent project by [averjek-stack](https://github.com/averjek-stack). Use it for navigation and tag preparation only. For operational decisions, consult the authorized source directly.
