# Ex.No:2(E) ACCESS MODIFIERS

## QUESTION:
Create a class Calculator with: One non-static method add(int a, int b) that returns the sum, One static method info() that says "Calculator is ready".

For example:

Input	
10
20
Result: 
Calculator is ready
Sum: 30


## AIM:
To write a Java program to demonstrate static and non-static methods using a Calculator class.

## ALGORITHM :

1. Start the program.
2. Create a Calculator class with add() and static info() methods.
3. Call the static info() method using the class name.
4. Get two integer inputs and create a Calculator object.
5. Call the add() method to calculate and display the sum, then stop the program.

## PROGRAM:
 ```
/*
Program to implement a Access Modifiers using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;

class Calculator {
    int add(int a,int b){
        return a+b;
    }
    static void info(){
        System.out.println("Calculator is ready");
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc=new Scanner(System.in);
        Calculator.info();
        int a=sc.nextInt();
        int b=sc.nextInt();
        
        Calculator c=new Calculator();
        System.out.println("Sum: "+ c.add(a,b));
        sc.close();
    }
}
```

## OUTPUT:

<img width="652" height="405" alt="image" src="https://github.com/user-attachments/assets/62dded17-2b94-4284-a720-2ffc8608a518" />

## RESULT:
Thus, the Java program was successfully executed to demonstrate static and non-static methods and display the sum of two numbers.
