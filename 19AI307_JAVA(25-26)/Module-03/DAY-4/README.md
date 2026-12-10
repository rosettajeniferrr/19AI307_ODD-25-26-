# Ex.No:3(D)    INTERFACE 

## QUESTION:
You are programming bots that analyze weather data. Each bot must implement a common interface and give a prediction.
 Bot Types:

SunBot: Predicts "HOT" if temperature > 30, else "MODERATE".

RainBot: Predicts "COLD" if temperature < 20, else "WARM".
Input:

temperature
botType (1 for SunBot, 2 for RainBot)Output:
Prediction as a string.

For example:

Input	Result
35 1   HOT


## AIM:
To demonstrate interfaces in Java using weather prediction bots.

## ALGORITHM :
1. Create a WeatherBot interface with a predict method.
2. Implement the interface using SunBot and RainBot classes.
3. Accept temperature and bot type as input.
4. Predict the weather based on the selected bot.
5. Display the weather prediction.

## PROGRAM:
 ```
/*
Program to implement a Interface using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;

interface WeatherBot {
    String predict(int temperature);
}

class SunBot implements WeatherBot {
    public String predict(int temperature) {
        return temperature > 30 ? "HOT" : "MODERATE";
    }
}

class RainBot implements WeatherBot {
    public String predict(int temperature) {
        return temperature < 20 ? "COLD" : "WARM";
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int temperature = sc.nextInt();
        int botType = sc.nextInt();

        WeatherBot bot;

        if (botType == 1) {
            bot = new SunBot();
        } else {
            bot = new RainBot();
        }

        System.out.println(bot.predict(temperature));
    }
}
```

## OUTPUT:

<img width="612" height="276" alt="image" src="https://github.com/user-attachments/assets/c1f61ee3-f6cd-42aa-9c3a-c6a3e765c495" />

## RESULT:
The program successfully predicts and displays the weather condition using interfaces in Java.
