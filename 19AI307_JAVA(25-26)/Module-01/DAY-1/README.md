# Ex.No:1(A) INTRODUCTION TO JAVA PROGRAMMING, DATA TYPES, VARIABLES AND OPERATORS

## QUESTION:
Lovely is a treasure hunter and has reached the final chamber of the dungeon. To unlock the treasure chest, she must enter a secret 4-digit code.

A riddle appears on the wall:
"The code is hidden in the numbers you enter. Solve these puzzles to form it!"

The puzzle has 4 steps:
First digit = sum of the first two numbers
Second digit = difference between the third and fourth numbers
Third digit = product of the second and fourth numbers
Fourth digit = remainder when third number is divided by first number

Input Format:
Enter four numbers as input (integers):

<number1>
<number2>
<number3>
<number4>
Output Format:

The treasure code
The treasure code is: <digit1><digit2><digit3><digit4>

## AIM:
To write a Java program to perform arithmetic operations using four input numbers and generate a treasure code.

## ALGORITHM :
1. Start the program.
2. Get four integer inputs from the user.
3. Add the first two numbers and subtract the fourth number from the third number.
4. Multiply the second and fourth numbers, and find the remainder of the third number divided by the first number.
5. Display the treasure code and stop the program.


## PROGRAM:
 ```
/*
Program to implement variables and Operators using Java
Developed by: Rosetta Jenifer C
RegisterNumber: 212225230230
*/
```

## Sourcecode.java:
```
import java.util.Scanner;
public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        
        int num1=sc.nextInt();
        int num2=sc.nextInt();
        int num3=sc.nextInt();
        int num4=sc.nextInt();
        
        int digi1=num1+num2;
        int digi2=num3-num4;
        int digi3=num2*num4;
        int digi4=num3%num1;
        
        System.out.println("The treasure code is: "+ digi1 + digi2 + digi3 + digi4);
        sc.close();
    }
}
```

## OUTPUT:
<img width="722" height="440" alt="Screenshot 2026-12-09 152054" src="https://github.com/user-attachments/assets/e9618806-f01d-4de1-ab0b-614616fec885" />


## RESULT:
Thus, the Java program was successfully executed to perform arithmetic operations and generate the treasure code.
