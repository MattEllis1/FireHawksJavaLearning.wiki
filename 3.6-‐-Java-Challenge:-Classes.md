# Welcome to the ReefScape Programming Adventure!

Welcome to the FireHawks' Java Programming Workshop! Today, we'll embark on a fun and exciting adventure through the world of **ReefScape**, where you'll learn to create Java programs while helping the FireHawks' robot, Falcon, navigate and score in the underwater-themed game. If you're ready, grab your coding goggles and get ready for a dive into **Classes** in Java!

---

## 🌊 Problem Statement:

In this activity, you're going to design a simple program to simulate Falcon's actions in the world of ReefScape. You’ll create a Java class called `Robot` to represent Falcon. Your `Robot` class will have properties like its **name**, **teamNumber**, and **currentLevel**, as well as methods such as:
- Climbing onto a Cage.
- Scoring Coral at a specific Reef level.
- Picking up and scoring Algae.

By the end of the activity, you’ll have a working program that shows how Falcon can score points and dominate the ReefScape field!

---

## ⚙️ Instructions:

1. Create a class called `Robot` with the following attributes (variables):
   - `name` (String): The robot’s name.
   - `teamNumber` (int): The team's number.
   - `currentLevel` (int): The Reef level where the robot is currently scoring Coral (start at 0).
   - `collectedCoral` (boolean): Indicates whether Falcon is carrying Coral.
   - `collectedAlgae` (boolean): Indicates whether Falcon is carrying Algae.

2. Add a constructor to initialize the robot with its `name` and `teamNumber`.

3. Write methods for the following actions the robot can perform:
   - `pickUpCoral()`: Sets `collectedCoral` to `true` and prints a message.
   - `scoreCoral(int level)`: If the robot is holding Coral (`collectedCoral` is true), this method should:
     - Set `collectedCoral` to `false`.
     - Update the robot’s `currentLevel` to the given level.
     - Print a message indicating that Coral was successfully scored at the specified level.
   - `pickUpAlgae()`: Sets `collectedAlgae` to `true` and prints a message.
   - `scoreAlgae()`: If the robot is holding Algae (`collectedAlgae` is true), this method should:
     - Set `collectedAlgae` to `false`.
     - Print a message indicating that Algae was successfully scored.

4. In the `main` method:
   - Create an instance of the `Robot` class called `falcon`.
   - Use the methods you've created to simulate actions such as picking up Coral, scoring Coral at various levels, and scoring Algae.

---

## 📝 Example:

Here’s what your program might look like when run:

```plaintext
Welcome to the ReefScape Robot Simulator!
The FireHawks' robot, Falcon, is entering the field.

Falcon is picking up Coral...
Falcon is scoring Coral at Level 3...
Coral scored at Level 3!

Falcon is picking up Algae...
Falcon is scoring Algae in the Processor...
Algae successfully scored!

ReefScape simulation complete. Great job, FireHawks!
```


---

## 🧑‍💻 Starter Code:

```java
public class Robot {
    // Attributes
    private String name;
    private int teamNumber;
    private int currentLevel;
    private boolean collectedCoral;
    private boolean collectedAlgae;

    // Constructor
    public Robot(String name, int teamNumber) {
        //TODO: Initialize all class fields in constructor
    }

    // Method to pick up Coral
    public void pickUpCoral() {
        // TODO: Set collectedCoral to true and print a message
    }

    // Method to score Coral
    public void scoreCoral(int level) {
        // TODO: Check if holding Coral, update currentLevel, print message
    }

    // Method to pick up Algae
    public void pickUpAlgae() {
        // TODO: Set collectedAlgae to true and print a message
    }

    // Method to score Algae
    public void scoreAlgae() {
        // TODO: Check if holding Algae, print message
    }

    // Main method
    public static void main(String[] args) {
        // Create a Robot instance called Falcon
        Robot falcon = new Robot("Falcon", 9098);

        // Simulate picking up Coral and scoring it
        // TODO: Use pickUpCoral() and scoreCoral()

        // Simulate picking up Algae and scoring it
        // TODO: Use pickUpAlgae() and scoreAlgae()
    }
}
```

---

## 🚀 Challenges:

Want to take your ReefScape simulation to the next level? Here are some extra challenges to try:

- **Add Scoring Rules:** Implement point calculations based on the levels (e.g., Level 1 = 2 points, Level 2 = 3 points, etc.) and display the total score.
- **Add Coopertition:** Introduce a condition to check if Falcon scored at least two pieces of Algae to earn a "Coopertition Point."
- **Introduce Errors:** If Falcon tries to score without picking up Coral or Algae first, print an error message to inform the user.
- **Add GUI (Graphical User Interface):** Create a simple interface where users can click buttons to make Falcon perform actions.
- **Make it Interactive:** Allow users to input commands (e.g., "pick up Coral", "score at Level 4") and respond accordingly.

---

## 🎉 Ready to Rock the Reef?
Congratulations! You've just completed the ReefScape Robot Simulator and made Falcon dominate the field! You've explored the basics of Classes in Java, learned about properties and methods, and had some fun diving into ReefScape. Keep practicing and experimenting with the challenges to sharpen your skills. Remember, coding is a journey, and every line of code you write brings you closer to mastering it. Go FireHawks!
