# Ex.No:2(A) CLASS AND OBJECT

## QUESTION:
Create a class Vehicle with attributes as number, type and owner.

For example: 

Input	: 
TN10AB1234 Car Ravi 
TN22CD5678 Bike Meena

Result: 
TN10AB1234 | Car | Ravi 
TN22CD5678 | Bike | Meena 



## AIM:
To write a Java program to create a Vehicle class and store and display the details of two vehicles using objects.

## ALGORITHM :
1. Start the program.
2. Create a Vehicle class with number, type, and owner as data members.
3. Create two Vehicle objects.
4. Get the details of both vehicles from the user.
5. Display the details of both vehicles and stop the program.


## PROGRAM:
 ```
/*
Program to implement a Class and Objects using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;

class Vehicle{
    String number;
    String type;
    String owner;
}
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Vehicle v1 = new Vehicle();
        v1.number = sc.next();
        v1.type = sc.next();
        v1.owner = sc.next();

        Vehicle v2 = new Vehicle();
        v2.number = sc.next();
        v2.type = sc.next();
        v2.owner = sc.next();

        System.out.println(v1.number + " | " + v1.type + " | " + v1.owner);
        System.out.println(v2.number + " | " + v2.type + " | " + v2.owner);

        sc.close();
    }
}
```

## OUTPUT:
<img width="862" height="335" alt="image" src="https://github.com/user-attachments/assets/82a20329-2d9a-4afd-9fc6-46639e7693d8" />


## RESULT:
Thus, the Java program was successfully executed to store and display the details of two vehicles using objects.
