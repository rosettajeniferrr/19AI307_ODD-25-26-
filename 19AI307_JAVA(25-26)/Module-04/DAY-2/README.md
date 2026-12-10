# Ex.No:4(B)  IMPLEMENT SOLID PRINCIPLES IN JAVA PROGRAM 

## QUESTION:
In a large office, multiple departments send print jobs to a shared central printer. To manage load and prevent collision, a Print Spooler Manager handles all job submissions.
The IT team insists that there should be only one spooler manager instance in the entire system. Regardless of how many jobs or departments exist, all jobs must pass through this one manager.
Your task is to simulate a singleton print job queue. Each print job submitted increases the queue count.

Hidden Clue:
Use Singleton to manage shared access.

Count and log each print job submission.

Validate that state is preserved across all accesses.

Input Format:
First line: Integer n – number of print jobs

Next n lines: Each line contains the department name submitting the print job.

Output Format:
For each job, print:

[Department] submitted a print job. Total Jobs in Queue: [count]

## AIM:
To implement the Singleton design pattern in Java using a Print Spooler Manager.


## ALGORITHM :
1. Create a PrintSpoolerManager class.
2. Make the constructor private.
3. Create a static method to return a single instance.
4. Accept department names and submit print jobs.
5. Display the total number of jobs in the queue.


## PROGRAM:
 ```
/*
Program to implement a SOLID Principles in Java Program
Developed by: Rosetta Jenifer C
RegisterNumber:  21225230230
*/
```

## SOURCE CODE:
```
import java.util.*;

class PrintSpoolerManager{
    private static PrintSpoolerManager instance;
    private int count=0;
    
    private PrintSpoolerManager(){
    }
    public static PrintSpoolerManager getInstance(){
        if(instance==null){
            instance=new PrintSpoolerManager();
        }
        return instance;
    }
    public void submitJob(String department) {
      count++;
      System.out.println(department + " submitted a print job. Total Jobs in Queue: " + count);
    }
}
public class Main{
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        PrintSpoolerManager manager = PrintSpoolerManager.getInstance();

        for (int i = 0; i < n; i++) {
            String dept = sc.next();

            manager.submitJob(dept);
        }
        sc.close();
    }
}
```

## OUTPUT:
<img width="1232" height="457" alt="image" src="https://github.com/user-attachments/assets/6e1e5a4e-e670-4f01-93dc-be144f080d87" />


## RESULT:
The program successfully implements the Singleton pattern and manages print jobs using a single instance.
