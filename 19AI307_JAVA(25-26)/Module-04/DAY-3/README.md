# Ex.No:4(C)  COMPOSITION IN JAVA

## QUESTION:
A student can enroll in multiple courses. The relationship is many-to-many via association.
If No Courses were assigned, print "No courses enrolled." 

For example:

Input
Hariharan
2
React
Express
Result:
Hariharan's enrolled courses:
- React
- Express

## AIM:
To demonstrate the association between Student and Course classes using ArrayList in Java.

## ALGORITHM :

1. Create Course and Student classes.
2. Create an ArrayList to store courses.
3. Get the student's name and number of courses.
4. Add the courses to the student's list.
5. Display all enrolled courses.

## PROGRAM:
 ```
/*
Program to implement a Composition Concepts in Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.util.ArrayList;
import java.util.Scanner;

class Course {
    String name;
    
    Course(String name) {
        this.name = name;
    }
}
class Student {
    String name;
    ArrayList<Course> courses=new ArrayList<>();

    Student(String name){
        this.name = name;
    }
    void enroll(Course c){
        courses.add(c);
    }
    void showCourses(){
        System.out.println(name + "'s enrolled courses:");
        if(courses.isEmpty()){
            System.out.println("No courses enrolled.");
        }else{
            for(Course c : courses){
                System.out.println("- " + c.name);
            }
        }
    }
}
public class Main{
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        String name=sc.nextLine().trim();
        int n=Integer.parseInt(sc.nextLine().trim());
        Student student = new Student(name);
        for(int i=0;i<n;i++){
            student.enroll(new Course(sc.nextLine().trim()));
        }
        student.showCourses();
    }
}
```

## OUTPUT:

<img width="937" height="370" alt="image" src="https://github.com/user-attachments/assets/5e34da91-64fc-40a3-88ec-3a876cce25bc" />

## RESULT:
The program successfully stores and displays the courses enrolled by a student using ArrayList.
