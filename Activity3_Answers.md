# Activity 3: Comparing Procedural and Event-Driven Programming

## Part 1: Procedural Calculator Questions

**1. What is the exact order of steps in this program?**

1. Display the calculator title.
2. Ask the user to enter the first number.
3. Ask the user to enter an operator.
4. Ask the user to enter the second number.
5. Perform the calculation using a switch statement.
6. Display the result.
7. Close the scanner and end the program.

**2. What happens if the user enters the wrong input at step 2?**

The program displays "Invalid operator" and terminates without performing the calculation.

**3. Can the user calculate again without restarting the program?**

No. The program performs one calculation and then terminates.

**4. Who controls the flow of this program — the user or the program?**

The program controls the flow because it follows a fixed sequence of instructions.

## Part 2: Event-Driven Calculator Questions

**1. Can the user click buttons in any order?**

The user can interact with the buttons in different ways, but should follow the correct calculation sequence to get the expected result.

**2. What happens if the user makes a mistake?**

The user can press the C button to clear the display and start again. If the user divides by zero, the display shows "Error".

**3. Can the user calculate again without restarting?**

Yes. The user can perform multiple calculations using the same calculator window.

**4. Who controls the flow — the user or the program?**

The user controls the flow by clicking buttons. The program responds to each event.

**5. How many event handlers are in this program?**

There are four event handler definitions:
- Number button event handler.
- Operator button event handler.
- Equals button event handler.
- Clear button event handler.

## Part 3: Comparison Table

| Aspect | Procedural Programming | Event-Driven Programming |
|---|---|---|
| Who controls the flow? | The program controls the flow. | The user controls the flow through events. |
| Can user make mistakes and recover easily? | Recovery is limited; invalid input can terminate the program. | The user can press C to clear and start again. |
| Can user interact in any order? | No. The program follows a fixed sequence. | The user can interact with different buttons, following a valid calculation sequence. |
| How many possible execution paths? | Few, because the program follows a predefined sequence with limited branches. | Many, because different user actions create different execution paths. |
| Code organization | Organized as a sequence of instructions and calculations. | Organized around event handlers and GUI components. |
| User experience | Text-based and less interactive. | Graphical and interactive, using clickable buttons. |

## Part 4: Reflection

Procedural programming follows a fixed sequence of instructions controlled by the program, while event-driven programming responds to events such as button clicks. I prefer event-driven programming for interactive applications because it allows users to interact with the application easily. In procedural programming, the user must follow the instructions in a specific order. Event-driven programming gives users more freedom to perform actions and repeat tasks without restarting the application. Event-driven programming is better for graphical user interfaces because it uses event handlers to respond to user actions. This makes applications more interactive, flexible and user-friendly.