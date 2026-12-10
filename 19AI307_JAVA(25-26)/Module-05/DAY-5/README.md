# Ex.No:5(E) MULTITHREADING -SYNCHRONIZATION

## QUESTION:
Maintain two int variables a and b, read their initial values from user. Use synchronized block to swap them and print swapped values.

Input:
Two lines: a and b values

Output:
a = <swapped_a>
b = <swapped_b>
For example:

Input	Result
5
10
a = 10
b = 5


## AIM:
To demonstrate synchronization in Java by swapping two numbers safely.

## ALGORITHM :
1. Declare two integer variables.
2. Get two numbers from the user.
3. Create a lock object for synchronization.
4. Swap the numbers inside the synchronized block.
5. Display the swapped values.



## PROGRAM:
 ```
/*
Program to implement a Synchronization concept using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.*;
public class SwapSync{
    static int a,b;
    static final Object lock=new Object();
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        a=sc.nextInt();
        b=sc.nextInt();
        
        synchronized (lock) {
            int temp=a;
            a=b;
            b=temp;
        }
        System.out.println("a = "+a);
        System.out.println("b = "+b);
    }
}
```

## OUTPUT:

<img width="526" height="362" alt="image" src="https://github.com/user-attachments/assets/4c07a4cf-c9ab-4f95-bf61-e66238eb011c" />


## RESULT:
The program successfully swaps two numbers using a synchronized block in Java.
