# Ex.No:3(F) WRAPPER CLASS

## QUESTION:
Write a Java program to reverse a number using the Integer wrapper class and compare it with the original number.

Input	Result
121   121 is a palindrome number.
153	  153 is not a palindrome number.Reversed Number: 351


## AIM:
To check whether a given number is a palindrome or not using Java.


## ALGORITHM :
1. Get a number from the user.
2. Store the original number.
3. Reverse the number using a while loop.
4. Compare the original and reversed numbers.
5. Display whether the number is a palindrome or not.


## PROGRAM:
 ```
/*
Program to implement a Wrapper Class using Java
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
        Integer num=sc.nextInt();
        int original = num;
        int reverse = 0;
        
        while(num>0){
            reverse=reverse *10 + num %10;
            num/=10;
        }
        if(original == reverse){
            System.out.println(original + " is a palindrome number.");
        }else{
            System.out.println(original + " is not a palindrome number.\nReversed Number: " + reverse);
        }
        sc.close();
    }
}
```


## OUTPUT:

<img width="925" height="360" alt="image" src="https://github.com/user-attachments/assets/ab3b0a97-14d3-428d-95cb-7a9ba8a99e57" />


## RESULT:
The program successfully checks and displays whether the given number is a palindrome or not.
