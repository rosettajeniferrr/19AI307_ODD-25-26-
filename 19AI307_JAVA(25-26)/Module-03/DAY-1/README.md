# Ex.No:3(A) INHERITANCE AND AGGREGATION

## QUESTION:
A jewelry store tracks gold rates for different types of customers. The base class is Customer with attributes like customerId, name, and purchaseWeight (in grams). There are two types of customers: RegularCustomer and PremiumCustomer. RegularCustomer gets a fixed discount of 2% on the gold rate per gram. PremiumCustomer gets a 5% discount plus a special cashback. The base gold rate per gram is input at runtime. For each customer, calculate the final price they pay:
finalPrice = purchaseWeight * (goldRatePerGram - discount)
For PremiumCustomer, additionally show cashback amount (which is 1% of the final price).

## AIM:
To calculate the final gold purchase price based on customer type and discount.

## ALGORITHM :
1. Create a Customer class with customer details.
2. Create Regular and Premium customer subclasses.
3. Assign discounts of 2% and 5% respectively.
4. Calculate the final price and cashback for premium customers.
5. Display the customer details, discount, final price and cashback.

## PROGRAM:
 ```
/*
Program to implement a Inheritance and Aggregation using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.Scanner;
import java.text.DecimalFormat;

class Customer {
    String customerId, name;
    double purchaseWeight, goldRatePerGram;
    
    Customer(String customerId, String name, double purchaseWeight, double goldRatePerGram) {
        this.customerId = customerId;
        this.name = name;
        this.purchaseWeight = purchaseWeight;
        this.goldRatePerGram = goldRatePerGram;
    }
    
    double getDiscountRate() {
        return 0;
    }
    double calculateFinalPrice() {
        double discountAmount = goldRatePerGram * getDiscountRate() / 100;
        double effectiveRate = goldRatePerGram - discountAmount;
        return purchaseWeight * effectiveRate;
    }
    void display() {
        DecimalFormat df = new DecimalFormat("0.00");
        System.out.println("Customer ID: " + customerId);
        System.out.println("Name: " + name);
        System.out.println("Customer Type: General");
        System.out.println("Purchase Weight: " + purchaseWeight + " grams");
        System.out.println("Gold Rate per Gram: " + goldRatePerGram);
        System.out.println("Discount: " + getDiscountRate() + "%");
        System.out.println("Final Price: " + df.format(calculateFinalPrice()));
    }
}
class RegularCustomer extends Customer{
    RegularCustomer(String customerId,String name, double purchaseWeight, double goldRatePerGram){
        super(customerId,name,purchaseWeight,goldRatePerGram);
    }
    @Override
    double getDiscountRate(){
        return 2.0;
    }
    @Override
    void display(){
        DecimalFormat df = new DecimalFormat("0.00");
        System.out.println("Customer ID: " + customerId);
        System.out.println("Name: " + name);
        System.out.println("Customer Type: Regular");
        System.out.println("Purchase Weight: " + purchaseWeight + " grams");
        System.out.println("Gold Rate per Gram: " + goldRatePerGram);
        System.out.println("Discount: " + (int)getDiscountRate() + "%");
        System.out.println("Final Price: " + df.format(calculateFinalPrice()));
    }
}
class PremiumCustomer extends Customer{
    PremiumCustomer(String customerId,String name, double purchaseWeight, double goldRatePerGram){
         super(customerId,name,purchaseWeight,goldRatePerGram);
    }
    @Override
    double getDiscountRate(){
        return 5.0;
    }
    double calculateCashback(){
        return 0.01*calculateFinalPrice();
    }
    @Override
    void display(){
        DecimalFormat df=new DecimalFormat("0.00");
        System.out.println("Customer ID: " + customerId);
        System.out.println("Name: " + name);
        System.out.println("Customer Type: Premium");
        System.out.println("Purchase Weight: " + purchaseWeight + " grams");
        System.out.println("Gold Rate per Gram: " + goldRatePerGram);
        System.out.println("Discount: " + (int)getDiscountRate() + "%");
        System.out.println("Final Price: " + df.format(calculateFinalPrice()));
        System.out.println("Cashback: " + df.format(calculateCashback()));
    }
}
public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        String type=sc.next();
        String id=sc.next();
        String name=sc.next();
        double weight=sc.nextDouble();
        double goldRate=sc.nextDouble();
        if(type.equals("Regular")){
            RegularCustomer reg=new RegularCustomer(id,name,weight,goldRate);
            reg.display();
        }
        else if(type.equals("Premium")){
            PremiumCustomer prem=new PremiumCustomer(id,name,weight,goldRate);
            prem.display();
        }
        sc.close();
    }
}
```
## OUTPUT:
<img width="842" height="717" alt="image" src="https://github.com/user-attachments/assets/79ee33f2-76f5-48cc-92e5-78083fc29dc1" />

## RESULT:
The Java program successfully calculates and displays the final gold price based on customer type and discount.
