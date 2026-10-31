# Profiles, saving and sharing

**English** | [[Русский|RU-Profile-System]]

Select profiles in **Profiles**. A game profile supplies a baseline, a class profile refines it, and a car profile overrides individual values. **Universal** is for general controls; do not assume it automatically parents every game profile.

![Choose the profile context before editing controls or preparing a game.](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/profiles-en.png)

*Choose the profile context before editing controls or preparing a game.*

## Save and revert

- The top bar identifies the profile being edited. **Save Profile** saves its changes.
- **Undo** and change history revert edits. An arrow beside a field applies to that setting; its tooltip explains the revert action.
- Returning a number to its saved value should clear the save requirement if nothing else changed. Unchanged neighboring fields should not gain revert arrows.
- An explicit override and an inherited value can be numerically equal but mean different things: a later parent edit will not change an override. When checking inheritance, consider the source as well as the number.
- The top-bar `…` menu contains current-profile actions. The key-bindings page menu applies specifically to restoring or clearing bindings.

## Share

Use `.vwh` import/export and share codes in the interface. Check the destination context before importing and save edits you want to retain. User profiles live separately from the application; extracting an update should not require copying profiles into the program folder.

---

Screenshots show the current PRO interface in preview mode, without connected devices or a running game. Values are examples, not evidence of hardware or game compatibility. Some features are absent in Free.
