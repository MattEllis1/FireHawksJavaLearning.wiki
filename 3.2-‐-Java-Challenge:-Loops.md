# Welcome to the ReefScape Java Loop Challenge! 🌊🤖

Hello FireHawks and aspiring programmers! Today, we're diving into the underwater world of ReefScape to explore **Java For Loops and While Loops**. 🐠💻 Our mission? To simulate the collection and scoring of Coral and Algae game pieces in ReefScape by using loops to automate repetitive tasks in your Java program. Are you ready to steer your virtual robot, Falcon, to victory?

Let's take on this challenge together as we maneuver through loops and practice some cool programming skills. 🚀

---

## 🌊 Problem Statement:

In the ReefScape competition, your robot Falcon collects Coral and Algae to score points for the team. Your job in this activity is to write a Java program that simulates Falcon collecting a specific number of Coral and Algae, one by one, using loops. 🌀

The program should:

1. Ask the user how many Coral and Algae Falcon should collect. 
2. Use a `for` loop to simulate collecting Coral.
3. Use a `while` loop to simulate collecting Algae.
4. Provide feedback to the user on the progress of Falcon's task.
5. Celebrate when the task is complete! 🎉

---

## ⚙️ Instructions:

1. Start by asking the user how many Coral pieces and Algae pieces Falcon should collect.
2. Use a **for loop** to print a message for each Coral Falcon collects, such as `Coral 1 collected!`, `Coral 2 collected!`, and so on.
3. Use a **while loop** to print a message for each Algae Falcon collects, such as `Algae 1 collected!`, `Algae 2 collected!`, etc.
4. When all Coral and Algae are collected, print a celebratory message like `All tasks complete! Falcon has scored for the FireHawks!`.

---

## 📝 Example:

### Sample Input:
How many Coral should Falcon collect? 3
How many Algae should Falcon collect? 2



### Sample Output:

```plaintext
Starting Coral collection...
Coral 1 collected!
Coral 2 collected!
Coral 3 collected!
Coral collection complete!

Starting Algae collection...
Algae 1 collected!
Algae 2 collected!
Algae collection complete!

All tasks complete! Falcon has scored for the FireHawks!
```

---

## 🧑‍💻 Starter Code:

```java
import java.util.Scanner;

public class ReefScapeLoopChallenge {
    public static void main(String[] args) {
        // Create a Scanner object to get user input
        Scanner scanner = new Scanner(System.in);

        // Step 1: Ask for the number of Coral and Algae to collect
        System.out.print("How many Coral should Falcon collect? ");
        int coralCount = scanner.nextInt();

        System.out.print("How many Algae should Falcon collect? ");
        int algaeCount = scanner.nextInt();

        // Step 2: Use a for loop for Coral collection
        System.out.println("Starting Coral collection...");
        // TODO: Add your for loop here to collect Coral

        System.out.println("Coral collection complete!");

        // Step 3: Use a while loop for Algae collection
        System.out.println("Starting Algae collection...");
        // TODO: Add your while loop here to collect Algae

        System.out.println("Algae collection complete!");

        // Step 4: Print the final celebratory message
        System.out.println("All tasks complete! Falcon has scored for the FireHawks!");

        // Close the scanner
        scanner.close();
    }
}
```

---

## 🚀 Challenges:
Want to level up your ReefScape skills and make this task more interesting? Try these ideas:

- **Randomized Collection Time:** Add a random delay between each collection to simulate the different times it might take Falcon to collect items. Use Thread.sleep(milliseconds) to introduce a pause.
- **Dynamic Points System:** Assign point values to Coral and Algae and calculate the total score at the end.
	- Coral = 5 points (for L4)
	- Algae = 4 points (for Barge)
- **Error Checking:** Add input validation to make sure the user enters positive numbers only!


## 🎉 Ready to Rock the Reef?

🎉 Congratulations, FireHawks! You’ve just completed the ReefScape Java Loop Challenge and helped Falcon score for the team. This activity was more than just a coding exercise—it was a step closer to becoming a programming pro! Keep practicing and experimenting with loops and other concepts.

Remember, every great coder started just like you, and the sky is the limit. Or in this case, the Barge is the limit! 🌟🚀

Keep soaring high, FireHawks. 🔥🦅


