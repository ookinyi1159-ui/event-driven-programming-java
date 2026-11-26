# Bug Fix Documentation

## Bug 1: Blocking the EDT

- **Symptom:** The user interface freezes when the Process button is clicked.
- **Cause:** The long operation runs on the Event Dispatch Thread (EDT), blocking other GUI activities.
- **Fix:** Run the long operation in a background thread and update the GUI using `SwingUtilities.invokeLater()`.
- **Code Change:** Used `new Thread(() -> {...}).start()` to perform the five-second operation in the background. Used `SwingUtilities.invokeLater()` to update the status label and re-enable the button.

## Bug 2: Missing Listener

- **Symptom:** Clicking the Increment button does nothing.
- **Cause:** No ActionListener was registered on the button.
- **Fix:** Added an ActionListener to the increment button.
- **Code Change:** Added an event handler that increases the count variable and updates the label to display the new count.

## Bug 3: Wrong Thread

- **Symptom:** The clock updates from a background thread, which can cause unpredictable GUI behaviour.
- **Cause:** The GUI label was updated directly from a background thread instead of the Event Dispatch Thread.
- **Fix:** Used `SwingUtilities.invokeLater()` for GUI updates.
- **Code Change:** Wrapped the time-label update inside `SwingUtilities.invokeLater()` so that Swing components are updated safely on the EDT.

## Bug 4: Memory Leak

- **Symptom:** Buttons disappear from the interface, but references to them remain in memory.
- **Cause:** Buttons were removed from the user interface but remained stored in the `createdButtons` list.
- **Fix:** Cleared the list when removing all buttons.
- **Code Change:** Added `createdButtons.clear()` after `buttonPanel.removeAll()` to remove the stored references.

## Conclusion

This activity helped me understand common mistakes in event-driven programming and how to fix them. I learned the importance of keeping the Event Dispatch Thread responsive, registering event listeners, updating Swing components on the correct thread, and managing memory properly.