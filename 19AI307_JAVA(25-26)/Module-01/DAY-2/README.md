# Ex.No:1(B) CONDITIONAL STATEMENT

## QUESTION:
Aliens scan DNA numbers:

If the DNA number is divisible by 2 and ends in 4, they accept it.
If the DNA number is divisible by 2 but ends in anything else, it’s a suspect.
If the DNA is odd, they reject it.

The program will print one of the following statements based on the input:

Accepted
Suspect
Rejected
For example:

Input	Result
64    Accepted

## AIM:
To write a Java program to check the DNA number and display whether it is Accepted, Rejected, or Suspect.


## ALGORITHM :
1. Start the program.
2. Get the DNA number as input from the user.
3. Check whether the DNA number is odd. If odd, print "Rejected".
4. If even, check whether the last digit is 4. If yes, print "Accepted".
5. Otherwise, print "Suspect" and stop the program.


## PROGRAM:
 ```
/*
Program to implement a conditional statement using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;

public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        int dna=sc.nextInt();
        if(dna % 2 != 0){
            System.out.println("Rejected");
        }
        else if(dna % 10 == 4){
            System.out.println("Accepted");
        }
        else{
            System.out.println("Suspect");
        }
        sc.close();
    }
}
```

## OUTPUT:
<img width="516" height="361" alt="image" src="https://github.com/user-attachments/assets/8e34dc45-d1f6-4fcb-88d1-091f3c7f42d0" />



## RESULT:
Thus, the Java program was successfully executed to check the DNA number and display the appropriate result.
