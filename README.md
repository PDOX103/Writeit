# Writeit Ridmik Style Avro v10

Fixes in v10:

1. Top 🌐 button now opens Android keyboard/input-method picker instead of switching Bangla/English.
2. Selected text deletion fixed: if a word, sentence, or multi-line text is selected, tapping backspace deletes the whole selected text.
3. Shift behavior updated:
   - Single tap Shift: uppercase next English letter only.
   - Double tap Shift: Caps Lock.
   - Tap Shift while Caps Lock is enabled: returns to lowercase.
   - Key labels change between lowercase and uppercase.
   - Shift key uses active visual style when enabled/locked.
   - Auto-capitalization after sentence punctuation and new line.
4. Bottom padding remains at 42dp + height extra to reduce hide-button overlap.
5. Existing Firebase upload, Avro, themes, clipboard, emoji, and Ridmik-style UI remain unchanged.
