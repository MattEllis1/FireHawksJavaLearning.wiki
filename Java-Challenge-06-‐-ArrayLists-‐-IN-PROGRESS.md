# Java Programming Challenge: ReefScape Scoring Decision Maker

Ahoy, FireHawks! 🌊 Welcome to an exciting ReefScape programming challenge. Today, you’ll embark on a journey to write Java If Statements and use your coding skills to help your team score points in the 2025 FIRST Robotics Competition game, ReefScape! In this activity, you’ll get to interact with a simplified version of the ReefScape game by programming methods to score Coral and Algae for your alliance.

Let’s dive in and have fun coding like true ReefScape strategists! 🚀

---

## 🌊 Problem Statement:

In the ReefScape game, robots score points by placing Coral and Algae on different sections of the field. Your robot, Falcon, must decide how to score each game piece based on specific conditions:
1. Coral can be scored on the Reef at levels L1, L2, L3, or L4 depending on your robot's capabilities.
2. Algae can either be delivered to the Processor or scored in the Barge based on the game strategy.

## ⚙️ Instructions:

1. Take user inputs for the type of game piece (Coral or Algae) and where to score it.
2. Use if statements to decide whether the input is valid and calculates the score based on ReefScape rules.
3. Output the score earned or an error message if the input is invalid.

### Scoring Rules:
- If the game piece is Coral:
	- Level L1: 2 points per coral
	- Level L2: 3 points per coral
	- Level L3: 4 points per coral
	- Level L4: 5 points per coral
- If the game piece is Algae:
	- Scored in the Processor: 6 points per algae
	- Scored in the Barge: 4 points per algae

### Tasks:
1. User Input:
	- Ask the user to enter the type of game piece: "Coral" or "Algae".
	- If the game piece is Coral, ask the user for the reef level (L1, L2, L3, or L4).
	- If the game piece is Algae, ask the user where to deliver it (Processor or Barge).
2. Validate Input:
	- Use if statements to check if the game piece and location/reef level entered by the user are valid.
	- If the input is invalid, output a message indicating that the entry is not recognized.
3. Calculate Score:
	- Use if statements to determine the number of points based on the ReefScape scoring rules.
	- For valid inputs, output the points earned for scoring.

---

## 📝 Example:

Here’s an example of how the program might run:

Input:
```
Enter the type of game piece (Coral or Algae): Coral  
Enter the reef level (L1, L2, L3, L4): L3
```

Output:
```
You scored 4 points by placing Coral on Level L3.
```

Input:
```
Enter the type of game piece (Coral or Algae): Algae  
Enter the scoring location (Processor or Barge): Processor
```

Output:
```
You scored 6 points by delivering Algae to the Processor.
```

Input:
```
Enter the type of game piece (Coral or Algae): Coral  
Enter the reef level (L1, L2, L3, L4): L5
```

Output:
```
Invalid reef level. No points earned.
```

## 🧑‍💻 Starter Code:
Below is the skeleton code to get started. Complete the missing methods based on the instructions.

```java
import java.util.Scanner;
public class ReefScapeScoringDecision {
	public static void main(String[] args) {
		
		// Step 1: Create a Scanner object for user input.
		Scanner scanner = new Scanner(System.in);

		// Step 2: Ask the user for the type of game piece.
		System.out.print("Enter the type of game piece (Coral or Algae): ");
		String gamePiece = scanner.nextLine();
		
		// Step 3: Use if statements to determine actions based on the game piece.
	}
}
```

---

## 🚀 Challenges:
Ready to stretch your programming muscles? Try these bonus challenges:

1. Add support for Autonomous mode scoring (e.g., L3 = 6 points, L4 = 7 points). Let the user first specify whether they are scoring in Autonomous or Teleoperated mode.
2. Allow the user to input how many Coral or Algae they are scoring and calculate the total points based on multiple game pieces.

---

## 🎉 Ready to Rock the Reef?
Now it’s your turn! Customize the code, complete the missing methods, and see how high you can score. GO FIREHAWKS! 🚀
