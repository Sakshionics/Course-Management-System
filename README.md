# Course-Management-System (Sprint 1)
A menu-driven Course Registration System developed using Java. This project allows users to manage student course registrations efficiently using Java Collections and Exception Handling.

import java.util.HashMap;
import java.util.InputMismatchException;
import java.util.Map;
import java.util.Scanner;


class StudentNotFoundException extends Exception {
    public StudentNotFoundException(String message) {
        super(message);
    }
}

class DuplicateStudentException extends Exception {
    public DuplicateStudentException(String message) {
        super(message);
    }
}

class InvalidCourseException extends Exception {
    public InvalidCourseException(String message) {
        super(message);
    }
}
class Student {

    int studentId;
    String studentName;
    String email;
    String courseName;
    double fees;

    Student(int studentId, String studentName,
            String email, String courseName, double fees) {

        this.studentId = studentId;
        this.studentName = studentName;
        this.email = email;
        this.courseName = courseName;
        this.fees = fees;
    }

    void display() {

        System.out.println("Student ID: " + studentId);
        System.out.println("Student Name: " + studentName);
        System.out.println("Email: " + email);
        System.out.println("Course Name: " + courseName);
        System.out.println("Course Fees: " + fees);
        System.out.println("------------------------");
    }
}

public class CourseRegistrationSystem {


    static HashMap<Integer, Student> students =
            new HashMap<>();

    static Scanner sc = new Scanner(System.in);


    static String[] courses = {
        "Java", "Python", "Web Development",
        "SQL", "Data Analytics","C","C++","DOT NET"
    };

    // Add Registration

    static void addRegistration()
            throws DuplicateStudentException,
                   InvalidCourseException {

        System.out.print("Enter Student ID: ");
        int id = sc.nextInt();
        sc.nextLine();

        if (students.containsKey(id)) {
            throw new DuplicateStudentException(
                    "Student ID already exists!");
        }

        System.out.print("Enter Student Name: ");
        String name = sc.nextLine();

        System.out.print("Enter Email: ");
        String email = sc.nextLine();

        System.out.println("Available Courses:");

        for (int i = 0; i < courses.length; i++) {
            System.out.println((i + 1) + ". " + courses[i]);
        }

        System.out.print("Select Course Number: ");
        int choice = sc.nextInt();

        if (choice < 1 || choice > courses.length) {
            throw new InvalidCourseException(
                    "Invalid Course Selection!");
        }

        String course = courses[choice - 1];

        System.out.print("Enter Course Fees: ");
        double fees = sc.nextDouble();

        if (fees <= 0) {
            throw new InvalidCourseException(
                    "Course fees must be greater than zero!");
        }

        Student s = new Student(
                id, name, email, course, fees);

        students.put(id, s);

        System.out.println(
                "Course Registration Successful!");
    }


    static void displayRegistrations() {

        if (students.isEmpty()) {
            System.out.println("No Registrations Available!");
            return;
        }

        for (Map.Entry<Integer, Student> entry :
                students.entrySet()) {

            entry.getValue().display();
        }
    }


    static void searchStudent()
            throws StudentNotFoundException {

        System.out.print("Enter Student ID: ");
        int id = sc.nextInt();

        if (!students.containsKey(id)) {
            throw new StudentNotFoundException(
                    "Student Not Found!");
        }

        students.get(id).display();
    }


    static void updateRegistration()
            throws StudentNotFoundException,
                   InvalidCourseException {

        System.out.print("Enter Student ID: ");
        int id = sc.nextInt();
        sc.nextLine();

        if (!students.containsKey(id)) {
            throw new StudentNotFoundException(
                    "Student Not Found!");
        }

        Student s = students.get(id);

        System.out.print("Enter New Student Name: ");
        s.studentName = sc.nextLine();

        System.out.print("Enter New Email: ");
        s.email = sc.nextLine();

        System.out.println("Available Courses:");

        for (int i = 0; i < courses.length; i++) {
            System.out.println((i + 1) + ". " + courses[i]);
        }

        System.out.print("Select New Course Number: ");
        int choice = sc.nextInt();

        if (choice < 1 || choice > courses.length) {
            throw new InvalidCourseException(
                    "Invalid Course Selection!");
        }

        s.courseName = courses[choice - 1];

        System.out.print("Enter New Course Fees: ");
        double fees = sc.nextDouble();

        if (fees <= 0) {
            throw new InvalidCourseException(
                    "Invalid Course Fees!");
        }

        s.fees = fees;

        System.out.println(
                "Registration Updated Successfully!");
    }

    // Delete Registration

    static void deleteRegistration()
            throws StudentNotFoundException {

        System.out.print("Enter Student ID: ");
        int id = sc.nextInt();

        if (!students.containsKey(id)) {
            throw new StudentNotFoundException(
                    "Student Not Found!");
        }

        students.remove(id);

        System.out.println(
                "Registration Cancelled Successfully!");
    }


    static void searchByCourse() {

        sc.nextLine();

        System.out.print("Enter Course Name: ");
        String course = sc.nextLine();

        boolean found = false;

        for (Student s : students.values()) {

            if (s.courseName.equalsIgnoreCase(course)) {
                s.display();
                found = true;
            }
        }

        if (!found) {
            System.out.println(
                    "No Students Found in this Course!");
        }
    }


    public static void main(String[] args) {

        int choice = 0;

        do {
            try {

                System.out.println(
                        "\n===== COURSE REGISTRATION SYSTEM =====");

                System.out.println("1. Add Registration");
                System.out.println("2. Display All Registrations");
                System.out.println("3. Search Student");
                System.out.println("4. Update Registration");
                System.out.println("5. Delete Registration");
                System.out.println("6. Search By Course");
                System.out.println("7. Exit");

                System.out.print("Enter Choice: ");
                choice = sc.nextInt();

                switch (choice) {

                    case 1:
                        addRegistration();
                        break;

                    case 2:
                        displayRegistrations();
                        break;

                    case 3:
                        searchStudent();
                        break;

                    case 4:
                        updateRegistration();
                        break;

                    case 5:
                        deleteRegistration();
                        break;

                    case 6:
                        searchByCourse();
                        break;

                    case 7:
                        System.out.println("Thank You!");
                        break;

                    default:
                        System.out.println("Invalid Choice!");
                }

            } catch (StudentNotFoundException |
                     DuplicateStudentException |
                     InvalidCourseException e) {

                System.out.println("Error: " + e.getMessage());

            } catch (InputMismatchException e) {

                System.out.println(
                        "Please Enter Valid Input!");

                sc.nextLine();

            } catch (Exception e) {

                System.out.println("Error: " + e.getMessage());
                sc.nextLine();
            }

        } while (choice != 7);

        sc.close();
    }
}
