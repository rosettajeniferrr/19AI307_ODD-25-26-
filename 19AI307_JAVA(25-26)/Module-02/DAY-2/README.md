# Ex.No:2(B) METHODS

## QUESTION:
Create two methods:

Get the input for radius from the user.

double getArea(double r) → calculate the area and return the area(Don't print anything in this method).

void printArea(double area) → pass the calculated area to this method and print the area of a circle.

For example:

Input	2  
Result 12.56


## AIM:
To write a Java program to calculate the area of a circle using methods in a class.

## ALGORITHM :
1. Start the program.
2. Get the radius of the circle as input from the user.
3. Create a Circle class with getArea() and printArea() methods.
4. Calculate the area using the formula 3.14 × r × r.
5. Display the area up to two decimal places and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Methods using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;

class Circle{
    double getArea(double r){
        return 3.14 * r * r;
    }
    void printArea(double area){
        System.out.printf("%.2f%n",area);
    }
}
class prog{
    public static void main(String[] main){
        Scanner sc=new Scanner(System.in);
        double r=sc.nextDouble();
        Circle c = new Circle();
        double area= c.getArea(r);
        c.printArea(area);
        sc.close();
    }
}
```

## OUTPUT:
<img width="597" height="267" alt="image" src="https://github.com/user-attachments/assets/8169ca7b-38c2-49d0-8f06-76447b8a8100" />


## RESULT:
Thus, the Java program was successfully executed to calculate and display the area of a circle.
