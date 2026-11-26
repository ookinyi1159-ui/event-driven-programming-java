# ACTIVITY 2: BUILD THE EVENT LOOP

## Questions and Answers

**1. What happened to the other events while you were stuck on the slow handler?**

The other events remained waiting in the event queue because the event loop was busy processing the slow handler.

**2. What would a user see if this happened in a real application?**

The user would experience a frozen or unresponsive application. Buttons and other controls might not respond until the slow operation finishes.

**3. How could this problem be fixed?**

Long-running operations should be moved to background threads so that the event loop remains free to process other events.

## Reflection

The event queue stores events waiting to be processed by the application. The event loop continuously checks the queue to find events that need attention. When an event is found, the event loop sends it to the appropriate handler for processing. After processing the event, the loop continues checking for other events. The event loop should never be blocked because this prevents other events from being processed. A blocked event loop can make an application freeze and become unresponsive. Long-running tasks should therefore be handled in background threads.

## Conclusion

The event queue and event loop work together to ensure that an event-driven application responds to events in an organized manner.