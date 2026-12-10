# Ex.No:4(A) EXCEPTION HANDLING

## QUESTION:
You wrote a program that stores some input strings into a String array and prints each string in uppercase.
However, you're getting a NullPointerException.
What should you check in your array before calling .toUpperCase() on a element?

## AIM:
To demonstrate null value checking in a Java string array.

## ALGORITHM :

1. Create a string array of size one.
2. Get a string input from the user.
3. Check whether the input is "null".
4. If not null, convert the string to uppercase.
5. Otherwise, display "Null element".



## PROGRAM:
 ```
/*
Program to implement a Exception Handling using Java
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

        String[] arr=new String[1];
        String input=sc.next();
        
        if(!input.equals("null")){
            arr[0] = input;
        }
        if(arr[0] != null){
                System.out.println(arr[0].toUpperCase());
        }else{
            System.out.println("Null element");
        }
        
    }
}
```






## OUTPUT:
<img width="877" height="282" alt="image" src="https://github.com/user-attachments/assets/828b72d2-f2bb-4cde-aaca-40a24060f95c" />



## RESULT:
The program successfully checks null values and displays the string in uppercase or prints "Null element".
