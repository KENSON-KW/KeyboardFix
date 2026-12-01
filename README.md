# KeyboardFix

Pressing a key and getting the wrong symbol? KeyboardFix shows you what Windows receives and helps you make it type what’s printed on your keyboard. It runs offline.

## Install on Windows

1. Open the [KeyboardFix download page](https://github.com/KENSON-KW/KeyboardFix/releases/latest). Choose the **x64 installer** for an Intel or AMD PC, or the **ARM64 installer** for Windows on Arm. If you’re unsure, check **Settings → System → About → System type**.
2. Open the downloaded file ending in `-setup.exe` and follow the setup prompts.
3. Open **KeyboardFix** from the Start menu.

The installer is unsigned, so Windows may show a SmartScreen warning. If you choose the portable ZIP instead, right-click it, choose **Extract All**, and open `KeyboardFix.exe` from the extracted folder.

## Make an Arabic–English keyboard type its English symbols

The keyboard below has both scripts printed on the keys. Look for the `<` and `>` key immediately to the left of `1`.

<img src="docs/images/arabic-english-keyboard.jpg" width="640" alt="Close-up of the Arabic–English keyboard showing the less-than and greater-than key immediately to the left of 1.">

<details>
<summary>More photos of this keyboard</summary>

<p><img src="docs/images/arabic-english-keyboard-overview.jpg" width="640" alt="Wide view of the main typing area of the Arabic–English keyboard."></p>
<p><img src="docs/images/arabic-english-keyboard-enter.jpg" width="640" alt="Close-up of the right-hand keys, including the L-shaped New Line key."></p>

</details>

1. Open **Overview**. If you have more than one keyboard connected, choose yours under **Detected keyboard**.
2. If the layout hasn’t been confirmed, click **Identify keyboard layout → Check printed keycaps**. Answer using the symbols you can see on the keys. If your keyboard matches the one above and you still need to select a layout, open **Fix Layout**, search for `Arabic 102 QWERTY`, compare the preview, and choose **Confirm printed layout**.
3. Back on **Overview**, click **Match English**. When **Printed keys matched** appears, click **Open Notepad**. Press the key left of `1` once, then press it again while holding **Shift**. On this keyboard you should see `<` and then `>`.

![Before and after in Notepad. With the US layout, the key types a backtick on its own and a tilde with Shift. After Match English, it types less-than on its own and greater-than with Shift.](docs/images/match-english.svg)

Use **Match Arabic** to type using the Arabic labels. For a keyboard with one language printed on it, use **Match printed keys**. Leave **Keep after closing and restart** checked if you want Windows to reapply the fix after you sign in.

## Test a key or undo a change

- **See what Windows receives.** Open **Keyboard Tester**, click **Focus test**, and press the problem key. Press **F6** to return to navigation.
- **Fix one key.** Open **Change keys**, press the key, enter the replacement under **Type this instead**, and click **Save key change**. Use **Undo key change** to remove it.
- **Restore normal typing.** In **Change keys**, choose **Stop all key changes** to clear saved corrections for this Windows account.

If a layout is hard to match, [report a layout issue](https://github.com/KENSON-KW/KeyboardFix/issues/new) with your Windows version, keyboard model, and an example of what’s printed on the key and what it types.
