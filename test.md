# Welcome to the ReefScape Robot Programming Activity!

Hi FireHawks and future Master Programmers! 🚀 🌊

Today, your mission is to dive into the world of **Java Classes** while creating a ReefScape-inspired program. Just like the FireHawks robot Falcon interacts with Coral and Algae during matches, you’ll program your own virtual "robot" to manage these game pieces using Java. Let’s explore the exciting possibilities of the ReefScape game while learning about how classes work in Java. Ready to unleash your programming creativity? Let’s go!

---

## Problem Statement

Your goal is to create and manage a ReefScape-inspired "Robot" in Java! You will use classes and objects to model a robot that can collect Coral and Algae game pieces, perform actions like scoring Coral at different Reef levels, and store its points. You'll build the backbone of the FireHawks magic by coding your own virtual robot class! 🦅

---

## Instructions

1. Create a class called `Robot` that will represent a ReefScape robot.
2. The `Robot` class will have these properties:
   - `name` (String): The name of the robot.
   - `points` (int): The number of points the robot has scored so far.
   - `holdingCoral` (boolean): Whether the robot is currently holding a Coral game piece.
   - `holdingAlgae` (boolean): Whether the robot is currently holding an Algae game piece.
3. Add methods that allow the robot to:
   - Pick up Coral or Algae (but not both simultaneously).
   - Release Coral or Algae.
   - Score Coral on a specific level (L1, L2, L3, or L4) and update the points based on the ReefScape rules.
   - Deliver Algae to the Processor and update the points.
   - Print its current status (name, points, and whether it is holding a game piece).
4. Write a main method to create a `Robot` object, interact with it using the methods, and print the results.

---

## Example

Here’s an example input and output of the program:

**Input**: The user calls the following methods:
```text
- Robot picks up Coral.
- Robot scores Coral on level L3.
- Robot picks up Algae.
- Robot delivers Algae to the Processor.
- Check robot status.
Output:


Robot Name: Falcon
Points: 10
Currently Holding: Nothing
Starter Code
Here’s some skeleton code to get you started:


public class Robot {
    // Properties
    private String name;
    private int points;
    private boolean holdingCoral;
    private boolean holdingAlgae;

    // Constructor
    public Robot(String name) {
        this.name = name;
        this.points = 0;
        this.holdingCoral = false;
        this.holdingAlgae = false;
    }

    // Methods
    public void pickUpCoral() {
        // Logic for picking up Coral
    }

    public void pickUpAlgae() {
        // Logic for picking up Algae
    }

    public void releaseGamePiece() {
        // Logic for releasing Coral or Algae
    }

    public void scoreCoral(int level) {
        // Logic for scoring Coral based on the level (L1, L2, L3, L4)
    }

    public void deliverAlgaeToProcessor() {
        // Logic for delivering Algae to Processor
    }

    public void printStatus() {
        // Logic to print robot's current status (name, points, holding game piece)
    }

    // Main method
    public static void main(String[] args) {
        // Create a Robot object and interact with it
        Robot falcon = new Robot("Falcon");

        // Example method calls (you can fill these in as part of the activity)
        falcon.pickUpCoral();
        falcon.scoreCoral(3); // Score on level L3
        falcon.pickUpAlgae();
        falcon.deliverAlgaeToProcessor();
        falcon.printStatus();
    }
}
Challenges
Want to push your skills to the next level? Try these challenges!

Multiple Robots: Create multiple robot objects and have them interact with each other, like competing in ReefScape!
Scoring Accuracy: Add a check to ensure Coral and Algae cannot be scored unless the robot is holding the correct piece.
Advanced Status Printing: Enhance the printStatus() method to also include how many Coral and Algae were scored at each level.
Time-Limited Scoring: Simulate a timed match by introducing a time limit and preventing scoring after time runs out.
Endgame Climbing: Add a method to simulate endgame climbing and calculate points based on Shallow or Deep Cage.
Ending Message
Congratulations, FireHawks! 🎉 You’ve successfully programmed your own virtual ReefScape robot and explored Java Classes. Keep experimenting and expanding your robot—it’s just the beginning of what you can do! Remember, programming is not just about solving problems; it’s about creativity, innovation, and having fun as you build cool things. The coral reefs of programming await your genius. Stay awesome and keep coding! 💻 🌟

