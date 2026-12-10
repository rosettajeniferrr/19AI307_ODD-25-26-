# Ex.No:5(A) INPUTSTREAMREADER 

## QUESTION:
Write a program to read user input from the keyboard using InputStreamReader 

Input	Result
Manoj
Hello, Manoj!


## AIM:
To read a user's name using BufferedReader and display a greeting message in Java.

## ALGORITHM :
1. Import the required I/O packages.
2. Create a BufferedReader object.
3. Read the user's name.
4. Store the input in a string variable.
5. Display the greeting message.



## PROGRAM:
 ```
/*
Program to implement a InputStreamReader using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
public class Main{
    public static void main(String[] args) throws IOException{
        BufferedReader reader=new BufferedReader(new InputStreamReader(System.in));
        String name=reader.readLine();
        System.out.println("Hello, "+name+ "!");
    }
}
```


## OUTPUT:
<img width="632" height="252" alt="image" src="https://github.com/user-attachments/assets/bd0721e7-6264-488b-b115-2c00dfa2d4f4" />



## RESULT:
The program successfully reads the user's name and displays a greeting message.
