# Ex.No:1(D) ARRAYS

## QUESTION:
Write a Java program to sort an array in ascending order

For example:

Input	  Result
5       2 3 5 6 8
5
3
8
6
2 

## AIM:
To write a Java program to sort the given array elements in ascending order.

## ALGORITHM :

1. Start the program.
2. Get the size of the array from the user.
3. Read the array elements.
4. Sort the array using the Arrays.sort() method.
5. Display the sorted array and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Array concept using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;
import java.util.Arrays;

public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        
        int n=sc.nextInt();
        int[] a=new int[n];
        
        for(int i=0;i<n;i++){
            a[i]=sc.nextInt();
        }
        Arrays.sort(a);
        
        for(int i=0;i<n;i++){
            System.out.print(a[i] +" ");
        }
        sc.close();
    }
}
```


## OUTPUT:
<img width="475" height="632" alt="image" src="https://github.com/user-attachments/assets/5f938e55-71e5-438f-ba20-c94733eeaa92" />


## RESULT:
Thus, the Java program was successfully executed to sort the array elements in ascending order.
