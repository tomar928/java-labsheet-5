# java-labsheet-5
java

public class Main {

    // Q1. Student Encapsulation
    static class Student {
        private String name;
        private int rollNo;
        private double marks;

        public void setName(String name) {
            this.name = name;
        }

        public String getName() {
            return name;
        }

        public void setRollNo(int rollNo) {
            this.rollNo = rollNo;
        }

        public int getRollNo() {
            return rollNo;
        }

        public void setMarks(double marks) {
            this.marks = marks;
        }

        public double getMarks() {
            return marks;
        }

        public void displayDetails() {
            System.out.println("Name: " + getName());
            System.out.println("Roll No: " + getRollNo());
            System.out.println("Marks: " + getMarks());
        }
    }

    // Q2. Bank Account with Validation
    static class BankAccount {
        private String accountNumber;
        private String accountHolder;
        private double balance;

        public String getAccountNumber() {
            return accountNumber;
        }

        public void setAccountNumber(String accountNumber) {
            this.accountNumber = accountNumber;
        }

        public String getAccountHolder() {
            return accountHolder;
        }

        public void setAccountHolder(String accountHolder) {
            this.accountHolder = accountHolder;
        }

        public double getBalance() {
            return balance;
        }

        public void setBalance(double balance) {
            if (balance >= 0) {
                this.balance = balance;
            } else {
                System.out.println("Invalid balance!");
            }
        }

        public void deposit(double amount) {
            if (amount > 0) {
                balance += amount;
                System.out.println("Deposit successful: " + amount);
            } else {
                System.out.println("Invalid deposit amount!");
            }
        }

        public void withdraw(double amount) {
            if (amount > 0 && amount <= balance) {
                balance -= amount;
                System.out.println("Withdrawal successful: " + amount);
            } else {
                System.out.println("Invalid withdrawal!");
            }
        }
    }

    // Q3. Employee Salary Encapsulation
    static class Employee {
        private int employeeId;
        private String employeeName;
        private double salary;

        public void setEmployeeId(int employeeId) {
            this.employeeId = employeeId;
        }

        public int getEmployeeId() {
            return employeeId;
        }

        public void setEmployeeName(String employeeName) {
            this.employeeName = employeeName;
        }

        public String getEmployeeName() {
            return employeeName;
        }

        public void setSalary(double salary) {
            if (salary >= 0 && salary <= 1000000) {
                this.salary = salary;
            } else {
                System.out.println("Invalid salary!");
            }
        }

        public double getSalary() {
            return salary;
        }

        public void displayEmployee() {
            System.out.println("ID: " + employeeId);
            System.out.println("Name: " + employeeName);
            System.out.println("Salary: " + salary);
        }
    }

    // Q4. Animal -> Dog (Single Inheritance)
    static class Animal {
        void eat() {
            System.out.println("Animal is eating.");
        }

        void sleep() {
            System.out.println("Animal is sleeping.");
        }

        void makeSound() {
            System.out.println("Animal makes a sound.");
        }
    }

    static class Dog extends Animal {
        void bark() {
            System.out.println("Dog is barking.");
        }
    }

    // Q5. Person -> Student
    static class Person {
        String name;
        int age;

        void displayPerson() {
            System.out.println("Name: " + name);
            System.out.println("Age: " + age);
        }
    }

    static class CollegeStudent extends Person {
        int rollNo;
        String course;

        void displayStudent() {
            displayPerson();
            System.out.println("Roll No: " + rollNo);
            System.out.println("Course: " + course);
        }
    }

    // Q6. Employee -> Manager with Encapsulation
    static class Manager extends Employee {
        private String department;

        public void setDepartment(String department) {
            this.department = department;
        }

        public String getDepartment() {
            return department;
        }

        void displayManager() {
            System.out.println("Name: " + getEmployeeName());
            System.out.println("Salary: " + getSalary());
            System.out.println("Department: " + department);
        }
    }

    // Q7. Animal -> Dog -> Puppy (Multilevel Inheritance)
    static class Puppy extends Dog {
        void play() {
            System.out.println("Puppy is playing.");
        }
    }

    // Q8. Person -> Employee -> Manager
    static class PersonEmployee extends Person {
        int employeeId;

        void displayEmployeeInfo() {
            displayPerson();
            System.out.println("Employee ID: " + employeeId);
        }
    }

    static class DepartmentManager extends PersonEmployee {
        String department;

        void displayManagerInfo() {
            displayEmployeeInfo();
            System.out.println("Department: " + department);
        }
    }

    // Q9. Vehicle -> Car -> ElectricCar
    static class Vehicle {
        void start() {
            System.out.println("Vehicle started.");
        }

        void stop() {
            System.out.println("Vehicle stopped.");
        }
    }

    static class Car extends Vehicle {
        void drive() {
            System.out.println("Car is driving.");
        }
    }

    static class ElectricCar extends Car {
        void chargeBattery() {
            System.out.println("Electric car battery charging.");
        }
    }

    // Q10. Animal -> Dog and Cat (Hierarchical Inheritance)
    static class Cat extends Animal {
        void meow() {
            System.out.println("Cat is meowing.");
        }
    }

    // Q11. Person -> Student and Teacher
    static class SchoolStudent extends Person {
        String course;

        void study() {
            System.out.println(name + " is studying " + course);
        }
    }

    static class Teacher extends Person {
        String subject;

        void teach() {
            System.out.println(name + " teaches " + subject);
        }
    }

    // Q12. Employee -> Developer and Manager
    static class Developer extends Employee {
        String programmingLanguage;

        void writeCode() {
            System.out.println("Developer writes code in " + programmingLanguage);
        }
    }

    static class TeamManager extends Employee {
        String department;

        void conductMeeting() {
            System.out.println("Manager conducts meeting in " + department);
        }
    }

    // Q13. Method Overriding
    static class SoundDog extends Animal {
        @Override
        void makeSound() {
            System.out.println("Dog says: Woof Woof!");
        }
    }

    static class SoundCat extends Animal {
        @Override
        void makeSound() {
            System.out.println("Cat says: Meow Meow!");
        }
    }

    // Q14. Employee Salary Calculation
    static class SalaryEmployee {
        double calculateSalary() {
            return 30000;
        }
    }

    static class SalaryManager extends SalaryEmployee {
        @Override
        double calculateSalary() {
            return 50000;
        }
    }

    // Q15. Shape Area Overriding
    static class Shape {
        double calculateArea() {
            return 0;
        }
    }

    static class Circle extends Shape {
        double radius;

        Circle(double radius) {
            this.radius = radius;
        }

        @Override
        double calculateArea() {
            return Math.PI * radius * radius;
        }
    }

    static class Rectangle extends Shape {
        double length, width;

        Rectangle(double length, double width) {
            this.length = length;
            this.width = width;
        }

        @Override
        double calculateArea() {
            return length * width;
        }
    }

    // Q16. Camera + MusicPlayer -> Smartphone
    interface Camera {
        void takePhoto();
    }

    interface MusicPlayer {
        void playMusic();
    }

    static class Smartphone implements Camera, MusicPlayer {
        public void takePhoto() {
            System.out.println("Smartphone takes a photo.");
        }

        public void playMusic() {
            System.out.println("Smartphone plays music.");
        }
    }

    // Q17. Printer + Scanner -> MultiFunctionMachine
    interface Printer {
        void print();
    }

    interface Scanner {
        void scan();
    }

    static class MultiFunctionMachine implements Printer, Scanner {
        private String machineName;
        private int machineId;

        public void setMachineName(String machineName) {
            this.machineName = machineName;
        }

        public String getMachineName() {
            return machineName;
        }

        public void setMachineId(int machineId) {
            this.machineId = machineId;
        }

        public int getMachineId() {
            return machineId;
        }

        public void print() {
            System.out.println("Printing document.");
        }

        public void scan() {
            System.out.println("Scanning document.");
        }
    }

    // Q18. Vehicle -> Car -> ElectricCar + Electric
    interface Electric {
        void chargeBattery();
    }

    static class HybridVehicle extends Car implements Electric {
        public void chargeBattery() {
            System.out.println("Battery charging.");
        }
    }

    // Q19. Employee -> Developer + Programmer + Researcher
    interface Programmer {
        void writeCode();
    }

    interface Researcher {
        void conductResearch();
    }

    static class ResearchDeveloper extends Employee
            implements Programmer, Researcher {

        public void writeCode() {
            System.out.println("Developer writes code.");
        }

        public void conductResearch() {
            System.out.println("Developer conducts research.");
        }
    }

    // Q20. University Employee System
    static class UniversityEmployee {
        private int employeeId;
        private String employeeName;
        private double salary;

        public void setEmployeeId(int employeeId) {
            this.employeeId = employeeId;
        }

        public int getEmployeeId() {
            return employeeId;
        }

        public void setEmployeeName(String employeeName) {
            this.employeeName = employeeName;
        }

        public String getEmployeeName() {
            return employeeName;
        }

        public void setSalary(double salary) {
            if (salary >= 0) {
                this.salary = salary;
            } else {
                System.out.println("Invalid salary!");
            }
        }

        public double getSalary() {
            return salary;
        }

        void displayDetails() {
            System.out.println("ID: " + employeeId);
            System.out.println("Name: " + employeeName);
            System.out.println("Salary: " + salary);
        }

        double calculateSalary() {
            return salary;
        }
    }

    static class UniversityTeacher extends UniversityEmployee
            implements Researcher {

        String subject;

        void teach() {
            System.out.println("Teacher teaches " + subject);
        }

        @Override
        public void conductResearch() {
            System.out.println("Teacher conducts research.");
        }

        @Override
        double calculateSalary() {
            return super.calculateSalary() + 5000;
        }
    }

    static class VisitingTeacher extends UniversityTeacher {
        int hoursWorked;

        @Override
        double calculateSalary() {
            return hoursWorked * 500;
        }
    }

    static class Admin extends UniversityEmployee {
        String department;

        void manageDepartment() {
            System.out.println("Managing department: " + department);
        }
    }

    // MAIN METHOD
    public static void main(String[] args) {

        System.out.println("========== Q1 ==========");
        Student s = new Student();
        s.setName("Rahul");
        s.setRollNo(101);
        s.setMarks(85.5);
        s.displayDetails();

        System.out.println("\n========== Q2 ==========");
        BankAccount bank = new BankAccount();
        bank.setAccountNumber("12345");
        bank.setAccountHolder("Rahul");
        bank.setBalance(5000);
        bank.deposit(2000);
        bank.withdraw(1000);
        bank.withdraw(10000);
        bank.deposit(-500);
        System.out.println("Final Balance: " + bank.getBalance());

        System.out.println("\n========== Q3 ==========");
        Employee emp = new Employee();
        emp.setEmployeeId(1);
        emp.setEmployeeName("Amit");
        emp.setSalary(50000);
        emp.setSalary(1500000);
        emp.displayEmployee();

        System.out.println("\n========== Q4 ==========");
        Dog dog = new Dog();
        dog.eat();
        dog.sleep();
        dog.bark();

        System.out.println("\n========== Q5 ==========");
        CollegeStudent cs = new CollegeStudent();
        cs.name = "Rohan";
        cs.age = 20;
        cs.rollNo = 101;
        cs.course = "Java";
        cs.displayStudent();

        System.out.println("\n========== Q6 ==========");
        Manager manager = new Manager();
        manager.setEmployeeName("Aman");
        manager.setSalary(60000);
        manager.setDepartment("IT");
        manager.displayManager();

        System.out.println("\n========== Q7 ==========");
        Puppy puppy = new Puppy();
        puppy.eat();
        puppy.bark();
        puppy.play();

        System.out.println("\n========== Q8 ==========");
        DepartmentManager dm = new DepartmentManager();
        dm.name = "Karan";
        dm.age = 30;
        dm.employeeId = 201;
        dm.department = "Finance";
        dm.displayManagerInfo();

        System.out.println("\n========== Q9 ==========");
        ElectricCar ec = new ElectricCar();
        ec.start();
        ec.drive();
        ec.chargeBattery();
        ec.stop();

        System.out.println("\n========== Q10 ==========");
        Dog d = new Dog();
        Cat c = new Cat();
        d.eat();
        d.bark();
        c.eat();
        c.meow();

        System.out.println("\n========== Q11 ==========");
        SchoolStudent ss = new SchoolStudent();
        ss.name = "Neha";
        ss.course = "Computer Science";
        ss.displayPerson();
        ss.study();

        Teacher teacher = new Teacher();
        teacher.name = "Mr Sharma";
        teacher.subject = "Java";
        teacher.displayPerson();
        teacher.teach();

        System.out.println("\n========== Q12 ==========");
        Developer dev = new Developer();
        dev.setEmployeeName("Rahul");
        dev.setEmployeeId(101);
        dev.programmingLanguage = "Java";
        dev.displayEmployee();
        dev.writeCode();

        TeamManager tm = new TeamManager();
        tm.setEmployeeName("Amit");
        tm.setEmployeeId(102);
        tm.department = "IT";
        tm.displayEmployee();
        tm.conductMeeting();

        System.out.println("\n========== Q13 ==========");
        Animal sd = new SoundDog();
        Animal sc = new SoundCat();
        sd.makeSound();
        sc.makeSound();

        System.out.println("\n========== Q14 ==========");
        SalaryEmployee se = new SalaryEmployee();
        SalaryEmployee sm = new SalaryManager();
        System.out.println("Employee Salary: " + se.calculateSalary());
        System.out.println("Manager Salary: " + sm.calculateSalary());

        System.out.println("\n========== Q15 ==========");
        Circle circle = new Circle(5);
        Rectangle rectangle = new Rectangle(10, 4);
        System.out.println("Circle Area: " + circle.calculateArea());
        System.out.println("Rectangle Area: " + rectangle.calculateArea());

        System.out.println("\n========== Q16 ==========");
        Smartphone phone = new Smartphone();
        phone.takePhoto();
        phone.playMusic();

        System.out.println("\n========== Q17 ==========");
        MultiFunctionMachine machine = new MultiFunctionMachine();
        machine.setMachineName("HP Printer");
        machine.setMachineId(101);
        System.out.println("Machine: " + machine.getMachineName());
        System.out.println("ID: " + machine.getMachineId());
        machine.print();
        machine.scan();

        System.out.println("\n========== Q18 ==========");
        HybridVehicle hv = new HybridVehicle();
        hv.start();
        hv.drive();
        hv.chargeBattery();

        System.out.println("\n========== Q19 ==========");
        ResearchDeveloper rd = new ResearchDeveloper();
        rd.setEmployeeName("Vikas");
        rd.setEmployeeId(501);
        rd.displayEmployee();
        rd.writeCode();
        rd.conductResearch();

        System.out.println("\n========== Q20 ==========");
        UniversityTeacher ut = new UniversityTeacher();
        ut.setEmployeeId(1);
        ut.setEmployeeName("Dr. Sharma");
        ut.setSalary(50000);
        ut.subject = "Computer Science";
        ut.displayDetails();
        ut.teach();
        ut.conductResearch();
        System.out.println("Teacher Salary: " + ut.calculateSalary());

        VisitingTeacher vt = new VisitingTeacher();
        vt.setEmployeeId(2);
        vt.setEmployeeName("Dr. Verma");
        vt.hoursWorked = 20;
        vt.displayDetails();
        System.out.println("Visiting Teacher Salary: " + vt.calculateSalary());

        Admin admin = new Admin();
        admin.setEmployeeId(3);
        admin.setEmployeeName("Amit");
        admin.setSalary(40000);
        admin.department = "Administration";
        admin.displayDetails();
        admin.manageDepartment();
        System.out.println("Admin Salary: " + admin.calculateSalary());
    }
}
