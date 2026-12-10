# Ex.No:4(D) DESIGN PATTERN  ---- BEHAVIOUR PATTERN

## QUESTION:
Create a Student class and a StudentDAO interface with methods to add and retrieve students. Implement it with in-memory storage (ArrayList).

For example:

Input	Result
Muthu
21
CSE001
Muthu
21
CSE001

## AIM:
To implement the Data Access Object (DAO) design pattern in Java to manage student details.

## ALGORITHM :
1. Create a Student class with name, age and roll number.
2. Create a StudentDAO interface with required methods.
3. Implement the interface using StudentDAOImpl.
4. Accept student details and store them in an ArrayList.
5. Retrieve and display all student details.




## PROGRAM:
 ```
/*
Program to implement a Behaviour Pattern using Java
Developed by: 
RegisterNumber:  
*/
```

## SOURCE CODE:
```
import java.util.*;

class Student {
    private String name;
    private int age;
    private String rollNo;
    
    public Student(String name,int age,String rollNo){
        this.name=name;
        this.age=age;
        this.rollNo=rollNo;
    }
    public String getName(){
        return name;
    }
    public int getAge(){
        return age;
    }
    public String getRollNo(){
        return rollNo;
    }
}
interface StudentDAO {
    void addStudent(Student student);
    List<Student> getAllStudents();
}

class StudentDAOImpl implements StudentDAO {
    private List<Student> students = new ArrayList<>();
    
    public void addStudent(Student student) {
        students.add(student);
    }

    public List<Student> getAllStudents() {
        return students;
    }
}

public class Main{
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        StudentDAO dao=new StudentDAOImpl();
        
        String name=sc.nextLine().trim();
        int age=Integer.parseInt(sc.nextLine().trim());
        String rollNo=sc.nextLine().trim();
        
        dao.addStudent(new Student(name,age,rollNo));
        for(Student s: dao.getAllStudents()){
            System.out.println(s.getName());
            System.out.println(s.getAge());
            System.out.println(s.getRollNo());
        }
        sc.close();
    }
}
```


## OUTPUT:

<img width="606" height="467" alt="image" src="https://github.com/user-attachments/assets/7d6f0f12-f310-4d46-ba84-8da936b0ebf4" />


## RESULT:
The program successfully implements the DAO pattern to store, retrieve and display student details.
