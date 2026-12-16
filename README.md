# Petri Lab

## What the program does

Petri Lab is a Java program that simulates microbes living in a Petri dish. Each microbe has properties such as energy, size, generation, and whether it is alive. The dish stores microbes in an array and advances the simulation one tick at a time. Microbes can eat, lose energy, die, and divide when they have enough energy.

## Classes

- `Microbe` represents one microbe and contains its state and behavior, including eating, living, and dividing.
- `PetriDish` stores microbes in a fixed-size array and manages feeding, simulation ticks, removing dead microbes, and reports.
- `Main` creates the dish and microbes and runs the simulation.
- `PetriTests` runs checks for normal, boundary, and invalid inputs.

## Compile and run

The project uses Java 17 or newer. From the project folder, run:

```bash
javac -d out src/*.java
java -cp out Main
java -cp out PetriTests
```

## Screenshots
- Main output:![Main output](docs/screenshots/main1.png)
- Tests passing:![Tests](docs/screenshots/tests.png)

## Design notes

Fields are private so each class can protect its own data. Constructors initialize new objects and apply the assignment's rules for invalid values. `PetriDish` uses an array to store microbes, and a dish owns the microbes in its slots.

Why are there no setters for `species`, `energy`, and `generation`?**

`species` describes what kind of microbe it is, so it should not change after the microbe is created. `energy` and `generation` change only as part of specific actions: eating, living, and dividing. Keeping them without setters prevents other code from assigning values that bypass those rules. The class methods can update them while preserving the rules of the simulation.

**Why does `tick()` save `before = count` if a daughter cannot divide on its first tick?**

The saved count marks which microbes were already in the dish when the tick began. The dish advances only those microbes during that tick. A daughter created by division is added after that starting count, so it waits until the next tick to live or divide. This keeps every tick consistent and prevents new microbes from being processed immediately after they are born.

**One bug I encountered and how I fixed it**

I had an off-by-one error in the loop bound: I used `before - 1`, which stopped the loop before processing the last microbe that was present at the start of the tick. I corrected the loop so it processes every starting microbe, using the saved count as the loop limit (for example, `i < before`).

## AI use

I used Claude to understand the assignment and to learn about classes, objects, methods, and constructors. I also asked Claude to review my code and help me check it for mistakes, including the off-by-one loop error involving `before - 1`. Claude provided explanations and debugging suggestions.