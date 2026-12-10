# Ex.No:3(b) POLYMORPHISM

## QUESTION:
Write a Java program to simulate a hotel booking system using method overloading.

Create a program for a hotel booking system using method overloading. There are two types of bookings:

1. Single-day booking → Uses only room type

2. Multi-day booking → Uses both room type and number of nights

The program should:
Ask the user for the room type
Ask whether the user wants to book for multiple nights

Use overloaded methods to:
Print per-night charge if only room type is entered

Calculate total amount for multiple nights if the duration is entered

For example:

Input	
Single Room  
no
Result
Single Room   booked. ₹1000 per night.

## AIM:
To demonstrate method overloading in Java using a hotel room booking system.

## ALGORITHM :
1. Create a class with two booking methods.
2. Accept the room name and booking choice.
3. If the choice is yes, get the number of nights.
4. Calculate the total cost based on the nights.
5. Display the booking details and total amount




## PROGRAM:
 ```
/*
Program to implement a Polymorphism using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;
class prog{
    void booking(String room){
        System.out.println(room+"   booked. ₹1000 per night.");
    }
    void booking(String room,int nights){
        System.out.println(room + "   booked for " + nights +" nights. Total: ₹"+(1000 * nights));
    }
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        prog hotel=new prog();
        
        String room = sc.nextLine().trim();
        String choice =sc.nextLine().trim();
        
        if(choice.equalsIgnoreCase("yes")){
            int nights= Integer.parseInt(sc.nextLine().trim());
            hotel.booking(room,nights);
        }else{
            hotel.booking(room);
        }
        sc.close();
    }
}
```





## OUTPUT:
<img width="1212" height="396" alt="image" src="https://github.com/user-attachments/assets/6d79eba8-743b-4862-8892-28ae63a22ed9" />

## RESULT:
The program successfully demonstrates method overloading by booking hotel rooms with or without specifying the number of nights.
