# Ex.No:4(D) DESIGN PATTERN -- ABSTRACT FACTORY

## QUESTION:
You’re creating a cross-platform UI tool using the Abstract Factory pattern. Implement factories to create Button and Checkbox for "dark" and "light" themes. Let the user choose the theme, then generate UI components and display their types

For example:

Input	Result
dark
Dark Button created
Dark Checkbox created


## AIM:
To implement the Abstract Factory design pattern in Java for creating dark and light theme UI components.

## ALGORITHM :
1. Create Button and Checkbox interfaces.
2. Implement dark and light theme components.
3. Create an abstract UIFactory interface.
4. Select the factory based on the user’s theme input.
5. Create and display the selected button and checkbox.




## PROGRAM:
 ```
/*
Program to implement a Abstract Factory Pattern using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;

interface Button {
    void display();
}

interface Checkbox {
    void display();
}

// Dark Theme Components
class DarkButton implements Button {
    public void display() {
        System.out.println("Dark Button created");
    }
}

class DarkCheckbox implements Checkbox {
    public void display() {
        System.out.println("Dark Checkbox created");
    }
}

// Light Theme Components
class LightButton implements Button {
    public void display() {
        System.out.println("Light Button created");
    }
}

class LightCheckbox implements Checkbox {
    public void display() {
        System.out.println("Light Checkbox created");
    }
}

// Abstract Factory
interface UIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

// Dark Factory
class DarkFactory implements UIFactory {
    public Button createButton() {
        return new DarkButton();
    }

    public Checkbox createCheckbox() {
        return new DarkCheckbox();
    }
}

// Light Factory
class LightFactory implements UIFactory {
    public Button createButton() {
        return new LightButton();
    }

    public Checkbox createCheckbox() {
        return new LightCheckbox();
    }
}

// Main Class
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String theme = sc.nextLine().trim();

        UIFactory factory = null;

        if (theme.equalsIgnoreCase("dark")) {
            factory = new DarkFactory();
        } 
        else if (theme.equalsIgnoreCase("light")) {
            factory = new LightFactory();
        }

        if (factory != null) {
            Button button = factory.createButton();
            Checkbox checkbox = factory.createCheckbox();

            button.display();
            checkbox.display();
        } 
        else {
            System.out.println("Invalid theme");
        }

        sc.close();
    }
}
```

## OUTPUT:

<img width="790" height="381" alt="image" src="https://github.com/user-attachments/assets/aeaeb768-b49e-4d3f-ae94-ca43ad4a2db4" />


## RESULT:
The program successfully implements the Abstract Factory pattern to create dark and light theme UI components.
