# Ex.No:2(C) ACCESS SPECIFIERS

## QUESTION:
Write a Java program to create a class called BankAccount with private instance variables accountNumber and balance. Provide public getter and setter methods to access and modify these variables.

## AIM:
To write a Java program to demonstrate encapsulation using private data members and getter and setter methods in a BankAccount class.

## ALGORITHM :
1. Start the program.
2. Create a BankAccount class with private accountNumber and balance variables.
3. Define getter and setter methods to access and modify the private variables.
4. Get the account number and balance from the user.
5. Display the account details using getter methods and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Access Specifiers using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;

import java.util.Scanner;
class BankAccount {
    private String accountNumber;
    private double balance;
    
    public String getAccountNumber() {
        return accountNumber;
    }
    public void setAccountNumber(String accountNumber) {
        this.accountNumber = accountNumber;
    }
    public double getBalance() {
        return balance;
    }
    public void setBalance(double balance) {
        this.balance = balance;
    }
}

public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        BankAccount acc=new BankAccount();
        acc.setAccountNumber(sc.next());
        acc.setBalance(sc.nextDouble());
        System.out.println("Account Number: "+acc.getAccountNumber());
        System.out.println("Balance: "+acc.getBalance());
        sc.close();
    }
}
```

## OUTPUT:
<img width="1062" height="490" alt="image" src="https://github.com/user-attachments/assets/32195335-05c4-4015-8fb4-f0a573aadb3e" />


## RESULT:
Thus, the Java program was successfully executed to demonstrate encapsulation using getter and setter methods.
