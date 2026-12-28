# J3M StrobeLight

Configure headlight patterns for **Le Mans Ultimate** in **SimHub**. Save profiles, adjust the timing of each pulse and preview the result with two virtual headlights. You can assign wheel buttons and rotary encoders on the same page.

## Download and install

[Open releases](https://github.com/fundly147/J3M-StrobeLight/releases) and look for **J3M_StrobeLight_Setup.exe**. If the list is empty, the first build is still in testing.

1. Close Le Mans Ultimate and exit SimHub from the Windows system tray.
2. Run the installer, check the SimHub folder and choose **Install** or **Update**. The installer uses German labels (*Installieren* and *Aktualisieren*).
3. Start SimHub and enable **J3M StrobeLight** if prompted.
4. In Le Mans Ultimate, bind **H** to **Headlights** under **Keyboard**. You can leave the game's headlight flash action unassigned.
5. In SimHub, assign one wheel button to trigger your pattern. Keep that button free of other headlight bindings in the game.

## Try a pattern

Choose a profile and use the preview to check the timing. **Randomizer** picks 3 to 9 pulses and updates the timing controls. Use **Reset** (*Zurücksetzen*) to undo the roll before editing the profile. Automatic variation on each press is a separate option.

The preview runs inside SimHub. To test the actual headlights, start an offline session, keep the game in focus and wait for live telemetry. The plugin cannot detect online sessions. Use rapid patterns offline only. Avoid the preview if you are sensitive to flashing lights.

## Updates and recovery

The release installer connects **J3M Updater** to this repository. By default it checks GitHub at startup and every six hours. Drivers can change this setting, opt into beta releases or install updates when SimHub exits. Installation waits until Le Mans Ultimate has closed.

- Drivers only need the setup file. The updater downloads and verifies **J3M.Licht.j3m** automatically when installing an update.
- If you installed an earlier standalone build without an update source, run the release installer once to enable updates.
- To roll back, exit SimHub, run the installer for the current version and choose **Restore** (*Wiederherstellen*) if a backup is available.

Update packages carry a J3M signature. The Windows installer does not have an Authenticode signature, so Windows may show an unknown publisher.
