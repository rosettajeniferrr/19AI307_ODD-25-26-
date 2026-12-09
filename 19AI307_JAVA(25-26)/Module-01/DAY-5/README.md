# Ex.No:1(E) STRINGS AND MATH FUNCTION

## QUESTION:
Write a java program to replace each space with a hyphen.

Input        |	Result
hello world  | Modified string: hello-world


## AIM:
To write a Java program to replace all spaces in a string with hyphens (-).

## ALGORITHM :
1. Start the program.
2. Get a string as input from the user.
3. Use the replace() method to replace spaces with hyphens.
4. Store the modified string in a variable.
5. Display the modified string and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Strings and Math Function using Java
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
        String str=sc.nextLine();
            
        String result=str.replace(' ','-');
            
        System.out.println("Modified string: " +result);
            
        sc.close();
    }
}
```

## OUTPUT:
<img width="870" height="337" alt="image" src="https://github.com/user-attachments/assets/efe48170-5862-4533-9a0a-0bab32e6a194" />

## RESULT:
Thus, the Java program was successfully executed to replace spaces with hyphens in the given string.
