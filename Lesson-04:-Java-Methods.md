# Welcome to the ReefScape Java Challenge!

Ahoy, FireHawks! 🌊 Welcome to an exciting ReefScape programming challenge. Today, you’ll embark on a journey to write Java methods and use your coding skills to help your team score points in the 2025 FIRST Robotics Competition game, ReefScape! In this activity, you’ll get to interact with a simplified version of the ReefScape game by programming methods to score Coral and Algae for your alliance.

Let’s dive in and have fun coding like true ReefScape strategists! 🚀

---

## 🌊 Problem Statement:

Your mission is to score points for your alliance by writing Java methods that simulate some of the key actions in ReefScape. Specifically, your program should include methods to:

1. **Score Coral** on different levels of the Reef for varying points.
2. **Score Algae**, either in the Barge or the Processor.
3. Calculate the **total score** based on the game rules.

Your code should allow the user (the driver) to interactively choose between scoring Coral or Algae and input additional information (like the level for Coral) to simulate gameplay. The goal is to calculate the total points earned in a match for your team.

---

## ⚙️ Instructions:

1. Write a Java program that includes the following methods:
   - `scoreCoral(int level)` - Calculates points based on the Coral level (L1, L2, L3, or L4) scored.
   - `scoreAlgae(String location)` - Calculates points based on whether the Algae was scored in the Barge or the Processor.
   - `getTotalScore()` - Calculates and displays the total score after all scoring actions.
   
2. Use a `main` method to:
   - Ask the user to input their actions (e.g., scoring Coral or Algae).
   - Call the corresponding methods based on user input.
   - Keep a running total of points for the match.
   
3. Write user-friendly prompts and messages to guide input and output.

4. Handle edge cases gracefully (e.g., invalid input for Coral levels or Algae locations).

---

## 📝 Example:

Here’s an example of how the program might run:

```plaintext
Welcome to the ReefScape scoring simulator!
What would you like to score? (type "coral" or "algae")
coral
What level did you score the Coral on? (1, 2, 3, or 4)
3
You scored 4 points by scoring Coral on level 3!

Would you like to score another game piece? (yes or no)
yes
What would you like to score? (type "coral" or "algae")
algae
Where was the Algae scored? (type "barge" or "processor")
processor
You scored 6 points by scoring Algae in the processor!

Would you like to score another game piece? (yes or no)
no
Your total score is: 10 points. Great job!
```

---

## 🧑‍💻 Starter Code:
Below is the skeleton code to get started. Complete the missing methods based on the instructions.

```java
import java.util.Scanner;

public class ReefScapeScoring {

    // Method to calculate points for scoring coral
    public static int scoreCoral(int level) {
        // Add logic to return points based on the level
        return 0; // Placeholder; replace with actual logic
    }

    // Method to calculate points for scoring algae
    public static int scoreAlgae(String location) {
        // Add logic to return points based on the location
        return 0; // Placeholder; replace with actual logic
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int totalScore = 0;

        System.out.println("Welcome to the ReefScape scoring simulator!");
        boolean keepGoing = true;

        while (keepGoing) {
            // Add logic to perform the main program loop
        }

        System.out.println("Your total score is: " + totalScore + " points. Great job!");
        scanner.close();
    }
}
```

---

## 🚀 Challenges:
Ready to stretch your programming muscles? Try these bonus challenges:

- **Autonomous Scoring Bonus:** Add a method to calculate bonus points for scoring Coral during Autonomous mode. Modify the scoreCoral method to take an additional parameter indicating whether the action was during Autonomous.
- **Interface Customization:** Allow users to input multiple game pieces in a single action (e.g., scoring 3 pieces of Coral at different levels in one go).
- **Field Localization Integration:** Add simple logic to simulate deciding dynamically which level of the Reef is optimal to score based on available “space” (just for fun!).
- **Leaderboard Feature:** Store and display the top 3 highest scores from different sessions.

---

## 🎉 Ready to Rock the Reef?
Now it’s your turn! Customize the code, complete the missing methods, and see how high you can score. GO FIREHAWKS! 🚀
