# Ex.No:2(D) VARIABLE SCOPE AND CONSTRUCTOR

## QUESTION:
Write a program to demonstrate the use of a default constructor and display a message from it.

Input	: Ram
Result: 
Welcome, Ram! This is the default constructor.

## AIM:
To write a Java program to demonstrate the use of a default constructor in Java.

## ALGORITHM :
1. Start the program.
2. Create a class named prog.
3. Define a default constructor inside the class.
4. Get the user's name and display a welcome message.
5. Create an object to call the constructor and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Variable scope and Constructor using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;

class prog{
    prog(){
        Scanner sc=new Scanner(System.in);
        String name=sc.nextLine();
        System.out.println("Welcome, "+ name +"! This is the default constructor.");
        sc.close();
    }
    public static void main(String[] args){
        new prog();
    }
}
```
## OUTPUT:
<img width="1135" height="342" alt="image" src="https://github.com/user-attachments/assets/28b036af-8cf7-44fc-90f6-0f0d2b1377f0" />

## RESULT:
Thus, the Java program was successfully executed to demonstrate the use of a default constructor.
