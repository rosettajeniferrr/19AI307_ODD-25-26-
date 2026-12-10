# Ex.No:3(C) ABSTRACTION

## QUESTION:
Description:
Create abstract class GameScore with method finalScore().
Subclasses:

ArcadeGame: score = baseScore + (level × 100)

PuzzleGame: score = (attempts ≤ 3) ? 1000 - (attempts × 100) : 500

Input Format:

First line: 1 or 2
Second line: base, level (or attempts)

Output Format:

Final score (int)

## AIM:
To calculate game scores using abstract classes and method overriding in Java.

## ALGORITHM :
1. Create an abstract class with an abstract method finalScore().
2. Create ArcadeGame and PuzzleGame subclasses.
3. Accept the user's game choice and input values.
4. Calculate the score based on the selected game.
5. Display the final score.

## PROGRAM:
 ```
/*
Program to implement a Abstraction using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;

abstract class GameScore {
    abstract int finalScore();
}

class ArcadeGame extends GameScore {
    int base, level;

    ArcadeGame(int b, int l) {
        base = b;
        level = l;
    }

    int finalScore() {
        return base + (level * 100);
    }
}

class PuzzleGame extends GameScore {
    int attempts;

    PuzzleGame(int a) {
        attempts = a;
    }

    int finalScore() {
        return (attempts <= 3) ? 1000 - (attempts * 100) : 500;
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int choice = sc.nextInt();
        GameScore g;

        if (choice == 1) {
            int base = sc.nextInt();
            int level = sc.nextInt();
            g = new ArcadeGame(base, level);
        } else {
            int attempts = sc.nextInt();
            g = new PuzzleGame(attempts);
        }

        System.out.println(g.finalScore());
        sc.close();
    }
}
```


## OUTPUT:


<img width="857" height="292" alt="image" src="https://github.com/user-attachments/assets/702738de-9439-4ba0-86a4-456360076ee9" />

## RESULT:
The program successfully calculates and displays the final score for Arcade and Puzzle games using abstraction and method overriding.
