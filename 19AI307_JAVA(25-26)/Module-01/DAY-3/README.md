# Ex.No:1(C) LOOPING STATEMENT

## QUESTION:
The Fibonacci series is a sequence of numbers in which each number is the sum of the two preceding ones. The series starts with 0 and 1. Therefore, the beginning of the series looks like this:

0, 1, 1, 2, 3, 5, 8, 13, ...
Write a Java program that asks the user to enter how many terms of the Fibonacci series they want to display.
Use a for loop to generate the series.
The first two terms should always be 0 and 1.
From the third term onwards, each term should be calculated as the sum of the previous two terms.
Display the series in a clear and readable format.

For example:
Input	Result
1     Fibonacci Series: 0 1



## AIM:
To write a Java program to generate the Fibonacci series up to the given number of terms.

## ALGORITHM :
1. Start the program.
2. Get the number of terms as input from the user.
3. Initialize the first two Fibonacci numbers as 0 and 1.
4. Use a for loop to print the series and calculate the next number by adding the previous two numbers.
5. Display the Fibonacci series and stop the program.


## PROGRAM:
 ```
/*
Program to implement a Looping Statement using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;
public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        int n=sc.nextInt();
        int a =0,b=1;
        
        System.out.print("Fibonacci Series: ");
        
        for(int i=1;i<=Math.max(n,2);i++){
            System.out.print(a +" ");
            
            int c=a+b;
            a=b;
            b=c;
        }
        sc.close();
    }
}
```


## OUTPUT:
<img width="841" height="342" alt="image" src="https://github.com/user-attachments/assets/d81ce437-9242-4d27-929a-82c23d8ec1ee" />


## RESULT:
Thus, the Java program was successfully executed to generate the Fibonacci series.
