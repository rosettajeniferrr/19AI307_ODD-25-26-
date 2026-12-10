# Ex.No:5(B) SERIALIZATION AND DESERIALIZATION 

## QUESTION:
Write a Java program to serialize a collection of objects (like ArrayList<Student>) into a file.

Input	Result
2
101
Alice
89.5
102
Bob
92.0
Students serialized successfully into: students.dat
Students deserialized successfully from: students.dat

Deserialized Students:
Student{id=101, name='Alice', marks=89.5}
Student{id=102, name='Bob', marks=92


## AIM:
To demonstrate serialization and deserialization of student objects in Java using file handling.


## ALGORITHM :
1. Create a Student class implementing Serializable.
2. Accept student details from the user.
3. Store student objects in an ArrayList.
4. Serialize the list and save it into a file.
5. Deserialize the file and display the student details.



## PROGRAM:
 ```
/*
Program to implement a Serialization and Deserialization using Java
Developed by: Rosetta Jenifer C
RegisterNumber:  212225230230
*/
```

## SOURCE CODE:
```
import java.io.*;
import java.util.*;

// Student class must implement Serializable
class Student implements Serializable {
    private static final long serialVersionUID = 1L;

    private int id;
    private String name;
    private double marks;

    public Student(int id, String name, double marks) {
        this.id = id;
        this.name = name;
        this.marks = marks;
    }

    @Override
    public String toString() {
        return "Student{id=" + id + ", name='" + name + "', marks=" + marks + "}";
    }
}

public class StudentSerializationUserInput {

    // Serialize list of students
    public static void serializeStudents(List<Student> students, String fileName) {
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(fileName))) {
            oos.writeObject(students);
            System.out.println("Students serialized successfully into: " + fileName);
        } catch (IOException e) {
            System.out.println("Error during serialization: " + e.getMessage());
        }
    }

    // Deserialize list of students
    @SuppressWarnings("unchecked")
    public static List<Student> deserializeStudents(String fileName) {
        List<Student> students = null;
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(fileName))) {
            students = (List<Student>) ois.readObject();
            System.out.println("Students deserialized successfully from: " + fileName);
        } catch (IOException | ClassNotFoundException e) {
            System.out.println("Error during deserialization: " + e.getMessage());
        }
        return students;
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        List<Student> students = new ArrayList<>();

        int n = scanner.nextInt();
        scanner.nextLine(); 
        for(int i=0;i<n;i++){
            int id=scanner.nextInt();
            scanner.nextLine();
            String name=scanner.nextLine();
            double marks=scanner.nextDouble();
            scanner.nextLine();
            students.add(new Student(id,name,marks));
        }
        String fileName="students.dat";
        serializeStudents(students,fileName);
        List<Student> deserializedStudents=deserializeStudents(fileName);
    
        if (deserializedStudents != null) {
            System.out.println("\nDeserialized Students:");
            for (Student s : deserializedStudents) {
                System.out.println(s);
            }
        }

        scanner.close();
    }
}
```

## OUTPUT:
<img width="1235" height="807" alt="image" src="https://github.com/user-attachments/assets/ac8decb7-634b-43d6-9716-e73fdfd8b99a" />




## RESULT:
The program successfully serializes and deserializes student objects using file handling in Java.
