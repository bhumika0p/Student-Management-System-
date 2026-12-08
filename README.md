# Student-Management-System-
For Consultancy 
import java.util.ArrayList;
import java.util.Scanner;

class Student {

int id;
String name;
String address;
String phone;
String email;
String country;
String course;

double totalFee;
double amountPaid;

Student(int id, String name, String address,
        String phone, String email,
        String country, String course,
        double totalFee, double amountPaid) {

    this.id = id;
    this.name = name;
    this.address = address;
    this.phone = phone;
    this.email = email;
    this.country = country;
    this.course = course;
    this.totalFee = totalFee;
    this.amountPaid = amountPaid;
}

double getRemainingAmount() {
    return totalFee - amountPaid;
}

void display() {

    System.out.println("\n--------------------------------");
    System.out.println("Student ID: " + id);
    System.out.println("Name: " + name);
    System.out.println("Address: " + address);
    System.out.println("Phone: " + phone);
    System.out.println("Email: " + email);
    System.out.println("Country: " + country);
    System.out.println("Course: " + course);
    System.out.println("Total Consultancy Fee: " + totalFee);
    System.out.println("Amount Paid: " + amountPaid);
    System.out.println("Remaining Amount: " + getRemainingAmount());
    System.out.println("--------------------------------");
}

}

public class StudentManagement {

static ArrayList<Student> students = new ArrayList<>();
static Scanner sc = new Scanner(System.in);

static int nextId = 1;

// Safely read integer input
static int getInt(String message) {

    while (true) {
        try {
            System.out.print(message);
            return Integer.parseInt(sc.nextLine());

        } catch (NumberFormatException e) {
            System.out.println("Please enter a valid number!");
        }
    }
}

// Safely read decimal input
static double getDouble(String message) {

    while (true) {
        try {
            System.out.print(message);
            return Double.parseDouble(sc.nextLine());

        } catch (NumberFormatException e) {
            System.out.println("Please enter a valid amount!");
        }
    }
}

// Find student by ID
static Student findStudent(int id) {

    for (Student s : students) {

        if (s.id == id) {
            return s;
        }
    }

    return null;
}

// 1. Add Student
static void addStudent() {

    System.out.println("\n===== ADD NEW STUDENT =====");

    System.out.print("Enter Student Name: ");
    String name = sc.nextLine();

    System.out.print("Enter Address: ");
    String address = sc.nextLine();

    System.out.print("Enter Phone Number: ");
    String phone = sc.nextLine();

    System.out.print("Enter Email: ");
    String email = sc.nextLine();

    System.out.print("Enter Interested Country: ");
    String country = sc.nextLine();

    System.out.print("Enter Course: ");
    String course = sc.nextLine();

    double fee = getDouble("Enter Total Consultancy Fee: ");
    double paid = getDouble("Enter Amount Paid: ");

    if (fee <= 0 || paid < 0 || paid > fee) {

        System.out.println("Invalid Fee or Payment Amount!");
        return;
    }

    Student s = new Student(
            nextId++, name, address, phone,
            email, country, course, fee, paid
    );

    students.add(s);

    System.out.println("\nStudent Added Successfully!");
    System.out.println("Your Student ID is: " + s.id);
}

// 2. View All Students
static void viewStudents() {

    System.out.println("\n===== ALL STUDENTS =====");

    if (students.isEmpty()) {

        System.out.println("No Student Records Found!");
        return;
    }

    for (Student s : students) {
        s.display();
    }
}

// 3. Search Student
static void searchStudent() {

    int id = getInt("\nEnter Student ID to Search: ");

    Student s = findStudent(id);

    if (s != null) {

        System.out.println("\nStudent Found!");
        s.display();

    } else {

        System.out.println("Student Not Found!");
    }
}

// 4. Update Student
static void updateStudent() {

    int id = getInt("\nEnter Student ID to Update: ");

    Student s = findStudent(id);

    if (s != null) {

        System.out.print("Enter New Name: ");
        s.name = sc.nextLine();

        System.out.print("Enter New Address: ");
        s.address = sc.nextLine();

        System.out.print("Enter New Phone: ");
        s.phone = sc.nextLine();

        System.out.print("Enter New Email: ");
        s.email = sc.nextLine();

        System.out.println("\nStudent Updated Successfully!");

    } else {

        System.out.println("Student Not Found!");
    }
}

// 5. Delete Student
static void deleteStudent() {

    int id = getInt("\nEnter Student ID to Delete: ");

    Student s = findStudent(id);

    if (s != null) {

        students.remove(s);

        System.out.println("Student Deleted Successfully!");

    } else {

        System.out.println("Student Not Found!");
    }
}

// 6. Add Payment
static void addPayment() {

    int id = getInt("\nEnter Student ID: ");

    Student s = findStudent(id);

    if (s != null) {

        System.out.println("Student Name: " + s.name);
        System.out.println("Total Fee: " + s.totalFee);
        System.out.println("Already Paid: " + s.amountPaid);
        System.out.println("Remaining Balance: " + s.getRemainingAmount());

        double payment = getDouble("\nEnter New Payment Amount: ");

        if (payment <= 0 || payment > s.getRemainingAmount()) {

            System.out.println("Invalid Payment Amount!");
            return;
        }

        s.amountPaid += payment;

        System.out.println("\nPayment Added Successfully!");
        System.out.println("Total Amount Paid: " + s.amountPaid);
        System.out.println("Remaining Balance: " + s.getRemainingAmount());

    } else {

        System.out.println("Student Not Found!");
    }
}

// Main Method
public static void main(String[] args) {

    int choice = 0;

    do {

        System.out.println("\n========================================");
        System.out.println("       STUDENT MANAGEMENT SYSTEM");
        System.out.println("          EDUCATIONAL CONSULTANCY");
        System.out.println("========================================");

        System.out.println("1. Add New Student");
        System.out.println("2. View All Students");
        System.out.println("3. Search Student");
        System.out.println("4. Update Student");
        System.out.println("5. Delete Student");
        System.out.println("6. Add Payment");
        System.out.println("7. Exit");

        System.out.println("========================================");

        choice = getInt("Enter Your Choice: ");

        switch (choice) {

            case 1:
                addStudent();
                break;

            case 2:
                viewStudents();
                break;

            case 3:
                searchStudent();
                break;

            case 4:
                updateStudent();
                break;

            case 5:
                deleteStudent();
                break;

            case 6:
                addPayment();
                break;

            case 7:
                System.out.println("\nThank You for Using Our System!");
                break;

            default:
                System.out.println("\nInvalid Choice!");
                System.out.println("Please Select Between 1 and 7.");
                break;
        }

    } while (choice != 7);

    sc.close();
}

}
