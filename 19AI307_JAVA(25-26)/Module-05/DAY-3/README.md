# Ex.No:5(C)  FILE HANDLING USING JAVA
## QUESTION:

Write a program to count the number of characters in a file.

For example:

Input	Result
Hello World
Number of characters written to the file: 11

## AIM:
To count the number of characters in a given string using Java.

## ALGORITHM :
1. Import the Scanner class.
2. Create a Scanner object.
3. Read a line of text from the user.
4. Use the length() method to count characters.
5. Display the total number of characters.



## PROGRAM:
 ```
/*
Program to implement a File Handling using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.*;
public class CountCharacters{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        String line =sc.nextLine();
        System.out.println("Number of characters written to the file: "+line.length());
    }
}
```

## OUTPUT:

<img width="1252" height="365" alt="image" src="https://github.com/user-attachments/assets/ef2b3de3-75d9-4a4e-87b5-a903782ae1cf" />


## RESULT:
The program successfully counts and displays the number of characters in the given string.
