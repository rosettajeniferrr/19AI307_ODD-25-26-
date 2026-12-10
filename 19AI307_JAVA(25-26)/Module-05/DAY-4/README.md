# Ex.No:5(D) THREAD PRIORITY

## QUESTION:
Write a java program for set the priority and name of the current thread.

Note : Read the threadname from the User

Set the Priority as 2.

For example:

Input	Result
NewThread
Priority of Thread: 2
Name of Thread: NewThread
Thread[NewThread,2,main]


## AIM:
To demonstrate thread naming and priority setting in Java.

## ALGORITHM :
1. Create a Scanner object to get user input.
2. Get the current thread using currentThread().
3. Set the thread name entered by the user.
4. Set the thread priority to 2.
5. Display the thread name, priority and details.

## PROGRAM:
 ```
/*
Program to implement a Thread Priority Concept using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.*;
public class ThreadDemo{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        String name=sc.nextLine();
        Thread t=Thread.currentThread();
        t.setName(name);
        t.setPriority(2);
        System.out.println("Priority of Thread: "+t.getPriority());
        System.out.println("Name of Thread: "+t.getName());
        System.out.println(t);
    }
}
```

## OUTPUT:
<img width="872" height="237" alt="image" src="https://github.com/user-attachments/assets/82e12b63-3f24-4b5a-8140-0f544632a021" />



## RESULT:
The program successfully sets and displays the current thread's name, priority and details.
