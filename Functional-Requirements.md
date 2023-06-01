# Version 1.0
Should be in system tray
Should have “production” executable script 
Should have a CI/CD pipeline set up with Github Actions
- Pipeline should test application on MacOS environment
- Pipeline should test application on Windows 10 + 11 environment
- When executable started, should create popup informing user that app is active and how to use it
- When user presses “CMD+?”, helper popup should become active
- When user releases “CMD” with an active popup, helper popup should close
- Should have a header that says “Hotkeys”
- Should return focus to previous application when helper popup closed, or just not take focus at all
- Should have key-pairs for the following commands available on helper popup:
   - ⌘ + Shift + Right Arrow  ==> Select code right of cursor
   - ⌘ + Shift + Left Arrow ==> Select code left of cursor
   - ⌘ + / ==> Comment out code
   - ⌘ + X ==> Cut
   - ⌘ + C ==> Copy
   - ⌘ + V ==> Paste