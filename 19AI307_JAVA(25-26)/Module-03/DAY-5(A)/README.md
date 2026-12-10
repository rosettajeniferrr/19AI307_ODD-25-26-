# Ex.No:3(E) INNER CLASS

## QUESTION:
Write a Java program to create an inner class and access it from the outer class.

Input	Result
Manoj  Hello, Manoj! This message is from the Inner Class.


## AIM:
To demonstrate the use of an inner class in Java.

## ALGORITHM :
1. Create an outer class named prog.
2. Define an inner class inside the outer class.
3. Create a method to display a greeting message.
4. Create objects for the outer and inner classes.
5. Accept a name and display the greeting message.



## PROGRAM:
 ```
/*
Program to implement a InnerClass using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;
class prog{
    class Inner{
        void display(String name){
            System.out.println("Hello, "+name+"! This message is from the Inner Class.");
        }
    }
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        String name=sc.nextLine();
        prog obj=new prog();
        prog.Inner in=obj.new Inner();
        in.display(name);
    }
}
```





## OUTPUT:
<img width="1226" height="300" alt="image" src="https://github.com/user-attachments/assets/33fac9e2-dfa3-42a8-aa0e-787298bc026e" />




## RESULT:
The program successfully demonstrates inner class usage by displaying a greeting message to the user.
