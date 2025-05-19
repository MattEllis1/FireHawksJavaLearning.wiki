# Welcome to the ReefScape Java Programming Activity!
Get ready to dive deep into the ocean-themed world of **ReefScape**, the 2025 FIRST Robotics Competition game. Today’s activity will teach you how to use **ArrayLists** in Java while helping the **FireHawks** (Team 9098) organize game pieces for their robot, **Falcon**. Let’s save the reef and keep the oceans clean while learning some programming skills. Are you ready? Let’s go!

---

## 🌊 Problem Statement:
During the match, robots like **Falcon** need to keep track of the Coral and Algae game pieces they collect. Your task is to write a program that uses an **ArrayList** to manage these game pieces. The program should allow users to add, remove, and display the current status of game pieces collected by the FireHawks’ robot.

You’ll create a simple text interface that allows the user (representing a robot operator) to:
1. Add game pieces (`Coral` or `Algae`).
2. Remove game pieces (when Falcon scores them).
3. See what game pieces Falcon is carrying at any time.

---

## ⚙️ Instructions:

1. Create an **ArrayList** to store the game pieces collected by Falcon.
2. Write a menu-based program where the user can:
    - Press `1` to add a Coral to the ArrayList.
    - Press `2` to add Algae to the ArrayList.
    - Press `3` to remove a game piece.
    - Press `4` to display the current list of game pieces.
    - Press `5` to exit the program.
3. Make sure your program keeps running until the user chooses to exit.
4. Ensure the program handles errors, like trying to remove a game piece when the list is empty.

---

## 📝 Example:

Here’s what a session with the program might look like:

```plaintext
Welcome to ReefScape Game Piece Tracker!

Menu:

1. Add Coral
2. Add Algae
3. Remove Game Piece
4. Display Collected Game Pieces
5. Exit
Enter your choice: 1
Coral added!

Menu:

1. Add Coral
2. Add Algae
3. Remove Game Piece
4. Display Collected Game Pieces
5. Exit
Enter your choice: 2
Algae added!

Menu:

1. Add Coral
2. Add Algae
3. Remove Game Piece
4. Display Collected Game Pieces
5. Exit
Enter your choice: 4
Current Game Pieces: [Coral, Algae]

Menu:

1. Add Coral
2. Add Algae
3. Remove Game Piece
4. Display Collected Game Pieces
5. Exit
Enter your choice: 3
Removed: Coral

Menu:

1. Add Coral
2. Add Algae
3. Remove Game Piece
4. Display Collected Game Pieces
5. Exit
Enter your choice: 4
Current Game Pieces: [Algae]

Menu:

1. Add Coral
2. Add Algae
3. Remove Game Piece
4. Display Collected Game Pieces
5. Exit
Enter your choice: 5

Goodbye! Thanks for saving the Reef with the FireHawks!
```

---

## 🧑‍💻 Starter Code:

Here’s some starter code to help you get started:

```java
import java.util.ArrayList;
import java.util.Scanner;

public class ReefScapeGamePieceTracker {
    public static void main(String[] args) {
        // Create ArrayList to store game pieces
        ArrayList<String> gamePieces = new ArrayList<>();

        // Scanner for user inputs
        Scanner scanner = new Scanner(System.in);

        System.out.println("Welcome to ReefScape Game Piece Tracker!");

        boolean running = true;
        while (running) {
            // Display menu
            // TO DO: Create menu

            int choice = scanner.nextInt();
            scanner.nextLine(); // Consume newline

            // Handle user input
            // TO DO: Process user's input
        }

        scanner.close();
    }
}
```

## 🚀 Challenges:
Ready to stretch your programming muscles? Try these bonus challenges:

1. **Limit the Carrying Capacity:** Modify your program so the robot can hold a maximum of 1 Coral and 1 Algae at any time. Display an error if the user tries to add too many of either game piece.
2. **Enhance the User Interface:** Add additional messages or visuals (e.g., decorative lines or emojis) to make the menu more fun and engaging.
3. **Priority Removal:** When removing game pieces, allow the user to specify whether they want to remove Coral or Algae and handle the removal accordingly.
4. **Sort the Game Pieces:** Add a feature to display the game pieces sorted alphabetically or by type.
5. **Game Piece Scoring Simulation:** Add a feature to track how many points have been scored based on the game pieces removed from the list.

---
## 🎉 Ready to Rock the Reef?

Great job, ReefScape coder! 🐟🌊 You’ve just helped the FireHawks track and manage game pieces during their competition matches. By mastering ArrayLists, you've taken a big step towards becoming a rockstar Java programmer! Keep practicing, and remember, every line of code you write brings you closer to solving real-world problems (or competing in an epic robotics game!). Until next time, happy coding, and go FireHawks! 🚀🔥
