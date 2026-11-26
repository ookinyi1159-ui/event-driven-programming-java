# Event-Driven System Design

## System Name: Smart Home Controller

---

## Part 1: Event Sources

List all components that can generate events:

1. Lights Toggle - Generates events when the user switches lights ON or OFF.
2. Security Toggle - Generates events when the user arms or disarms the security system.
3. Door Sensor Button - Generates an event when the user simulates a door opening.
4. User Interface - Generates events when the user interacts with the controls.
5. System Status Display - Responds to events by displaying updated system information.

---

## Part 2: Events

| Event Name | Source | Description |
|---|---|---|
| Lights ON/OFF | Lights Toggle | Triggered when the user switches the lights on or off. |
| Security ARMED | Security Toggle | Triggered when the user activates security. |
| Security DISARMED | Security Toggle | Triggered when the user deactivates security. |
| Door Opened | Door Sensor Button | Triggered when the door button is clicked. |
| Intruder Detected | Door Sensor Button | Triggered when the door opens while security is armed. |

---

## Part 3: Event Handlers

| Event | Handler Action |
|---|---|
| Lights ON/OFF | Updates the lights button and displays whether the lights are on or off. |
| Security ARMED | Activates security and updates the system status. |
| Security DISARMED | Deactivates security and updates the system status. |
| Door Opened | Records the door event and updates the status display. |
| Intruder Detected | Displays an alarm message and changes the background to red. |

---

## Part 4: Event Flow Diagram

User clicks a control  
↓  
Event Source (Lights, Security or Door Button)  
↓  
Event Object is generated  
↓  
Event Queue receives the event  
↓  
Event Dispatch Thread (EDT) processes the event  
↓  
Appropriate Event Handler executes  
↓  
System Status and Event Log are updated

---

## Part 5: Potential Issues

1. Security may be left disarmed - Display the security status clearly and allow the user to arm it.
2. A door may open while security is armed - Trigger an alarm and display an intruder warning.
3. The GUI may freeze during lengthy operations - Keep lengthy tasks off the Event Dispatch Thread and update the GUI safely.

