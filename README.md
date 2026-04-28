# CS-23.252
ASSIGNMENT 1: Multilevel Inheritance
```
public class InheritanceTest {

  public static void main(String[] args) {

        TestA o1 = new TestA();
        TestB o2 = new TestB();
        TestC o3 = new TestC();
  o1.funA();
  o2.funA();
  o2.funB();
  o3.funA();
  o3.funB();
  o3.funC();

    }
    
}
class TestA{
  void funA(){
   System.out.println("In class A");
}  
}
class TestB extends TestA{
    void funB(){
     System.out.println("In class B");
}
    
}
class TestC extends TestB{
    void funC(){
     System.out.println("In class C");
}
    
}
```
Output:  <img width="652" height="268" alt="Screenshot 2026-04-28 220343" src="https://github.com/user-attachments/assets/35c77eda-5387-4989-9adb-a44c3648737b" />

Assignment 2: Hierarical Inheritance
```
public class Inheritance2 {
    public static void main(String[] args) {
      
        Test1 o1 = new Test1();
         Test2 o2 = new Test2();
         Test3 o3 = new Test3();

       o1.fun1();
       o2.fun1();
       o2.fun2();
       o3.fun1();
       o3.fun2();
       o3.fun3();
    }
    
}
class Test1{
 void fun1(){
     System.out.println("Test1");
 }   
}
class Test2 extends Test1{
    void fun2(){
      System.out.println("Test2");
    }
    
}
class Test3 extends Test2{
    void fun3(){
       System.out.println("Test3");
    }
}
```
Output:<img width="457" height="316" alt="Screenshot 2026-04-28 220638" src="https://github.com/user-attachments/assets/3c65b22c-cc3c-4f85-bb3d-82821b019599" />

ASSIGNMENT 3: Interface
```
public class INTERFACE {

    public static void main(String[] args) {
      
        C obj1 = new C();  
        A obj2 = new C();  
        B obj3 = new C();  

        obj1.fun1();  
        obj1.fun2();   
        obj1.fun3();   

        obj2.fun1();  
        obj3.fun2();   

    }
    
}

interface A{
  void fun1();
      
 
}
interface B{
    void fun2();
}
class C implements A,B{
  public void fun3(){
        System.out.println("fun3() is a method of class C");

    }

   public void fun1() {
         System.out.println("fun1() from interface A implemented in class C");

    }

  public void fun2() {
         System.out.println("fun2() from interface B implemented in class C");

    }
    
}
```
OUTPUT:<img width="590" height="366" alt="Screenshot 2026-04-28 220846" src="https://github.com/user-attachments/assets/5a2eb5c5-ec14-44c0-91c9-a8c6aa45fb29" />


ASSIGNMENT 4: Abstract Class
```
public class ABSTRACT {

    public static void main(String[] args) {
       
         D obj1 = new D(); 
        AbstractClass obj2 = new D(); 
        obj1.fun1();   
        obj1.fun2();   
        obj1.fun3();  

        obj2.fun1();  
        obj2.fun2();  

    }
    
}
abstract class AbstractClass {
    abstract void fun1();
    abstract void fun2();
}


class D extends AbstractClass {
    @Override
    public void fun1() {
        System.out.println("fun1() implemented in class C");
    }

    @Override
    public void fun2() {
        System.out.println("fun2() implemented in class C");
    }

    public void fun3() {
        System.out.println("fun3() is a method of class C itself");
    }
}
```
Output:<img width="479" height="287" alt="Screenshot 2026-04-28 221014" src="https://github.com/user-attachments/assets/a0e1edb4-3302-4d0f-9d35-2c468f1acf98" />

ASSIGNMENT 5: Calculator
```
public class MainClass {

    public static void main(String[] args) {
        
        Calculator obj = new Calculator();

        int a = 20;
        int b = 4;

        System.out.println("Addition: " + obj.add(a, b));
        System.out.println("Subtraction: " + obj.subtract(a, b));
        System.out.println("Multiplication: " + obj.multiply(a, b));
        System.out.println("Division: " + obj.divide(a, b));
    }
}
    
    

class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int subtract(int a, int b) {
        return a - b;
    }

    int multiply(int a, int b) {
        return a * b;
    }

    double divide(int a, int b) {
        if (b == 0) {
            System.out.println("Division by zero not allowed");
            return 0;
        }
        return (double) a / b;
    }
}
```
OUTPUT:<img width="447" height="311" alt="Screenshot 2026-04-28 221432" src="https://github.com/user-attachments/assets/5c6e8792-4ec6-4a78-8dad-ff7f7680be55" />


ASSIGNMENT 6: Distance 
```
import java.util.Scanner;

class Distance {

    int km;
    int cm;
    int mm;

    Distance(int x, int y, int z) {
        km = x;
        cm = y;
        mm = z;
    }

    Distance addDistance(Distance d) {

        int totalKm = km + d.km;
        int totalCm = cm + d.cm;
        int totalMm = mm + d.mm;

        if (totalMm >= 10) {
            totalCm = totalCm + (totalMm / 10);
            totalMm = totalMm % 10;
        }

        if (totalCm >= 100000) {
            totalKm = totalKm + (totalCm / 100000);
            totalCm = totalCm % 100000;
        }

        return new Distance(totalKm, totalCm, totalMm);
    }

    void display() {
        System.out.println(km + " km " + cm + " cm " + mm + " mm");
    }
}

public class MAIN {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter first distance (km cm mm): ");
        int km1 = sc.nextInt();
        int cm1 = sc.nextInt();
        int mm1 = sc.nextInt();

        System.out.print("Enter second distance (km cm mm): ");
        int km2 = sc.nextInt();
        int cm2 = sc.nextInt();
        int mm2 = sc.nextInt();

        Distance d1 = new Distance(km1, cm1, mm1);
        Distance d2 = new Distance(km2, cm2, mm2);

        Distance result = d1.addDistance(d2);

        System.out.print("Total Distance: ");
        result.display();

        sc.close();
    }
}
```
OUTPUT:<img width="681" height="331" alt="Screenshot 2026-04-28 221629" src="https://github.com/user-attachments/assets/2821efbb-b831-4d78-9d48-ed2326d8b516" />
 

ASSIGNMENT 7: Time
```
import java.util.Scanner;
public class MainTime {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter first time (hr min sec): ");
        int h1 = sc.nextInt();
        int m1 = sc.nextInt();
        int s1 = sc.nextInt();

        System.out.print("Enter second time (hr min sec): ");
        int h2 = sc.nextInt();
        int m2 = sc.nextInt();
        int s2 = sc.nextInt();

        Time t1 = new Time(h1, m1, s1);
        Time t2 = new Time(h2, m2, s2);

        Time result = t1.addTime(t2);

        System.out.print("Total Time: ");
        result.display();

        sc.close();
    }
    
}
class Time {

    int hr;
    int min;
    int sec;

    Time(int h, int m, int s) {
        hr = h;
        min = m;
        sec = s;
    }

    Time addTime(Time t) {

        int totalHr = hr + t.hr;
        int totalMin = min + t.min;
        int totalSec = sec + t.sec;

        if (totalSec >= 60) {
            totalMin = totalMin + (totalSec / 60);
            totalSec = totalSec % 60;
        }

        if (totalMin >= 60) {
            totalHr = totalHr + (totalMin / 60);
            totalMin = totalMin % 60;
        }

        return new Time(totalHr, totalMin, totalSec);
    }

    void display() {
        System.out.println(hr + " hr " + min + " min " + sec + " sec");
    }
}
```
OUTPUT:<img width="566" height="268" alt="Screenshot 2026-04-28 221830" src="https://github.com/user-attachments/assets/81534845-b6cc-4149-bedb-e1890f8b056e" />


ASSIGNMENT 8: Array Reverse
```
import java.util.Scanner;
public class ARR {
public static void main(String[] args) {

        ArrayReverse obj = new ArrayReverse();

        obj.input();
        obj.reverse();

        System.out.print("Reversed ");
        obj.display();
    }
}
class ArrayReverse {

    int arr[];
    int n;

    void input() {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of elements: ");
        n = sc.nextInt();

        arr = new int[n];

        System.out.println("Enter elements:");
        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }
    }

    void reverse() {
        for (int i = 0; i < n / 2; i++) {
            int temp = arr[i];
            arr[i] = arr[n - i - 1];
            arr[n - i - 1] = temp;
        }
    }

    void display() {
        System.out.println("Array elements:");
        for (int i = 0; i < n; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}

```
OUTPUT:<img width="455" height="338" alt="Screenshot 2026-04-28 222043" src="https://github.com/user-attachments/assets/17dc919f-a578-4087-a80c-1a55969e7771" />


ASSIGNMENT 9:Matrices
```
public class MATRICESS {

    public static void main(String[] args) {
        
        Matrix obj = new Matrix();

        obj.input();
        obj.addition();
        obj.multiplication();
        obj.transpose();
        obj.sumRows();
        obj.sumCols();
        obj.sumDiagonals();
    }
    
}
class Matrix {

    int a[][], b[][], result[][];
    int r, c;

    void input() {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter rows and columns: ");
        r = sc.nextInt();
        c = sc.nextInt();

        a = new int[r][c];
        b = new int[r][c];
        result = new int[r][c];

        System.out.println("Enter first matrix:");
        for (int i = 0; i < r; i++)
            for (int j = 0; j < c; j++)
                a[i][j] = sc.nextInt();

        System.out.println("Enter second matrix:");
        for (int i = 0; i < r; i++)
            for (int j = 0; j < c; j++)
                b[i][j] = sc.nextInt();
    }

    void addition() {
        System.out.println("Addition:");
        for (int i = 0; i < r; i++) {
            for (int j = 0; j < c; j++) {
                result[i][j] = a[i][j] + b[i][j];
                System.out.print(result[i][j] + " ");
            }
            System.out.println();
        }
    }

    void multiplication() {
    System.out.println("Multiplication:");

    int mul[][] = new int[r][c];

    for (int i = 0; i < r; i++) {
        for (int j = 0; j < c; j++) {
            mul[i][j] = 0;
            for (int k = 0; k < c; k++) {
                mul[i][j] = mul[i][j] + a[i][k] * b[k][j];
            }
            System.out.print(mul[i][j] + " ");
        }
        System.out.println();
    }
    
    }
    void transpose() {
        System.out.println("Transpose of first matrix:");
        for (int i = 0; i < c; i++) {
            for (int j = 0; j < r; j++) {
                System.out.print(a[j][i] + " ");
            }
            System.out.println();
        }
    }
    
    void sumRows() {
        System.out.println("Sum of rows (first matrix):");
        for (int i = 0; i < r; i++) {
            int sum = 0;
            for (int j = 0; j < c; j++) {
                sum += a[i][j];
            }
            System.out.println("Row " + i + ": " + sum);
        }
    }

    void sumCols() {
        System.out.println("Sum of columns (first matrix):");
        for (int i = 0; i < c; i++) {
            int sum = 0;
            for (int j = 0; j < r; j++) {
                sum += a[j][i];
            }
            System.out.println("Column " + i + ": " + sum);
        }
    }

    void sumDiagonals() {
        int mainDiag = 0, secDiag = 0;

        for (int i = 0; i < r; i++) {
            mainDiag += a[i][i];
            secDiag += a[i][r - i - 1];
        }

        System.out.println("Main Diagonal Sum: " + mainDiag);
        System.out.println("Secondary Diagonal Sum: " + secDiag);
    }
}
```
OUTPUT: <img width="473" height="727" alt="Screenshot 2026-04-28 223018" src="https://github.com/user-attachments/assets/5406d621-2a6e-46a1-bfbd-9c5d9e31344d" />


ASSIGNMENT 10: WITHOUT THREADS (Normal Execution)
```
public class NEWMAIN {

    public static void main(String[] args) {
        
        NumberPrinter obj = new NumberPrinter();
        obj.printNumbers();
    }
    
}
class NumberPrinter {
    void printNumbers() {
        int arr[] = {-100, -10, 10, 100};
        for (int i = 0; i < arr.length; i++) {
            System.out.println(arr[i]);
        }
    }
}
```
OUTPUT:<img width="427" height="400" alt="Screenshot 2026-04-28 223244" src="https://github.com/user-attachments/assets/7edab3f5-1b6e-4fad-a4f8-25a4d0afafde" />


ASSIGNMENT 11: WITH THREADS (Using Thread Class)
```
public class NEWMAIN {

    public static void main(String[] args) {
        int arr[] = {-100, -10, 10, 100};

        for (int i = 0; i < arr.length; i++) {
            NumberThread t = new NumberThread(arr[i]);
            t.start();
        }
    }
    
}
class NumberThread extends Thread {
    int number;

    NumberThread(int number) {
        this.number = number;
    }

    public void run() {
        System.out.println(number);<img width="455" height="253" alt="Screenshot 2026-04-28 223738" src="https://github.com/user-attachments/assets/e14d3c90-9c53-48a6-ab0c-f998583c3693" />

    }
}

```
OUTPUT: <img width="455" height="253" alt="Screenshot 2026-04-28 223738" src="https://github.com/user-attachments/assets/4f5f7707-c31a-4ef4-a08b-8d4b9820294d" />


ASSIGNMENT 12: USING RUNNABLE INTERFACE
```
public class NEWMAIN {

    public static void main(String[] args) {
           int arr[] = {-100, -10, 10, 100};

        for (int i = 0; i < arr.length; i++) {
            Thread t = new Thread(new NumberRunnable(arr[i]));
            t.start();
        }
    }
    
}
class NumberRunnable implements Runnable {
    int number;

    NumberRunnable(int number) {
        this.number = number;
    }

    public void run() {
        System.out.println(number);
    }
}
```
OUTPUT: <img width="455" height="253" alt="Screenshot 2026-04-28 223738" src="https://github.com/user-attachments/assets/3af7f893-71eb-4786-aa91-e33327b87feb" />


ASSIGNMENT 13: WITH THREADS + join()
```
class NumberThread extends Thread {
    int number;

    NumberThread(int number) {
        this.number = number;
    }

    public void run() {
        System.out.println(number);
    }
}

class NEWMAIN {
    public static void main(String[] args) {
        int arr[] = {-100, -10, 10, 100};

        for (int i = 0; i < arr.length; i++) {
            NumberThread t = new NumberThread(arr[i]);
            t.start();

            try {
                t.join();   // wait for this thread to finish before next starts
            } catch (InterruptedException e) {
                System.out.println(e);
            }
        }
    }
}
```
OUTPUT: <img width="455" height="253" alt="Screenshot 2026-04-28 223738" src="https://github.com/user-attachments/assets/1f719249-3981-49d1-b98a-956b341c48af" />


ASSIGNMENT 14: Student Registration Form
```
import java.sql.*;
import java.util.Scanner;

class Student {
    int id, age, marks;
    String name, gender, course, email, phone, address, city;

    void input() {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter ID: ");
        id = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter Name: ");
        name = sc.nextLine();

        System.out.print("Enter Age: ");
        age = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter Gender: ");
        gender = sc.nextLine();

        System.out.print("Enter Course: ");
        course = sc.nextLine();

        System.out.print("Enter Email: ");
        email = sc.nextLine();

        System.out.print("Enter Phone: ");
        phone = sc.nextLine();

        System.out.print("Enter Address: ");
        address = sc.nextLine();

        System.out.print("Enter Marks: ");
        marks = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter City: ");
        city = sc.nextLine();
    }
}

class DB {
    Connection con;

    void connect() {
        try {
            Class.forName("oracle.jdbc.driver.OracleDriver");

            con = DriverManager.getConnection(
                "jdbc:oracle:thin:@localhost:1521:xe",
                "system",
                "password" // change this
            );

            System.out.println("Connected to Oracle!");
        } catch (Exception e) {
            System.out.println("Connection Error: " + e);
        }
    }

    void insert(Student s) {
        try {
            String sql = "INSERT INTO STUDENT VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)";
            PreparedStatement ps = con.prepareStatement(sql);

            ps.setInt(1, s.id);
            ps.setString(2, s.name);
            ps.setInt(3, s.age);
            ps.setString(4, s.gender);
            ps.setString(5, s.course);
            ps.setString(6, s.email);
            ps.setString(7, s.phone);
            ps.setString(8, s.address);
            ps.setInt(9, s.marks);
            ps.setString(10, s.city);

            ps.executeUpdate();
            System.out.println("Record Inserted Successfully!");

        } catch (Exception e) {
            System.out.println("Insert Error: " + e);
        }
    }
}

public class StudentApp {
    public static void main(String[] args) {

        Student s = new Student();
        s.input();

        DB db = new DB();
        db.connect();
        db.insert(s);
    }
}
```
OUTPUT: <img width="1491" height="472" alt="Screenshot 2026-04-27 130517" src="https://github.com/user-attachments/assets/ae968b9b-baf2-4964-a92c-40cc90ebd649" />

ASSIGNMENT 15: Simple Calculator Using JFrame
```
import javax.swing.*;
import java.awt.event.*;

class Calculator extends JFrame implements ActionListener {

    JTextField t1, t2;
    JLabel l1, l2, l3;
    JButton b1, b2, b3, b4;

    Calculator() {
        // Labels
        l1 = new JLabel("Enter First Number:");
        l1.setBounds(50, 50, 150, 30);

        l2 = new JLabel("Enter Second Number:");
        l2.setBounds(50, 100, 150, 30);

        l3 = new JLabel("Result:");
        l3.setBounds(50, 150, 200, 30);

        // TextFields
        t1 = new JTextField();
        t1.setBounds(200, 50, 150, 30);

        t2 = new JTextField();
        t2.setBounds(200, 100, 150, 30);

        // Buttons
        b1 = new JButton("+");
        b1.setBounds(50, 200, 60, 40);

        b2 = new JButton("-");
        b2.setBounds(120, 200, 60, 40);

        b3 = new JButton("*");
        b3.setBounds(190, 200, 60, 40);

        b4 = new JButton("/");
        b4.setBounds(260, 200, 60, 40);

        b1.addActionListener(this);
        b2.addActionListener(this);
        b3.addActionListener(this);
        b4.addActionListener(this);

        add(l1); add(l2); add(l3);
        add(t1); add(t2);
        add(b1); add(b2); add(b3); add(b4);

        setSize(400, 350);
        setLayout(null);
        setVisible(true);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
    }

    public void actionPerformed(ActionEvent e) {
        double num1 = Double.parseDouble(t1.getText());
        double num2 = Double.parseDouble(t2.getText());
        double result = 0;

        if (e.getSource() == b1) {
            result = num1 + num2;
        } else if (e.getSource() == b2) {
            result = num1 - num2;
        } else if (e.getSource() == b3) {
            result = num1 * num2;
        } else if (e.getSource() == b4) {
            result = num1 / num2;
        }

        l3.setText("Result: " + result);
    }
}

public class CalculatorApp {
    public static void main(String[] args) {
        new Calculator();
    }
}
```
OUTPUT: <img width="1180" height="802" alt="Screenshot 2026-04-27 131024" src="https://github.com/user-attachments/assets/de5f9b03-cf35-4874-824a-ac4b88d047c5" />

ASSIGNMENT 16: Shape Buttons App
```
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

// Custom Button Class
class ShapeButton extends JButton {

    String shape;

    ShapeButton(String text, String shape) {
        super(text);
        this.shape = shape;
        setContentAreaFilled(false); // remove default background
        setFocusPainted(false);
    }

    protected void paintComponent(Graphics g) {
        Graphics2D g2 = (Graphics2D) g;

        // Different shapes
        if (shape.equals("circle")) {
            g2.setColor(Color.CYAN);
            g2.fillOval(0, 0, getWidth(), getHeight());

        } else if (shape.equals("oval")) {
            g2.setColor(Color.PINK);
            g2.fillOval(0, 0, getWidth(), getHeight()/2);

        } else if (shape.equals("round")) {
            g2.setColor(Color.ORANGE);
            g2.fillRoundRect(0, 0, getWidth(), getHeight(), 30, 30);

        } else if (shape.equals("rect")) {
            g2.setColor(Color.LIGHT_GRAY);
            g2.fillRect(0, 0, getWidth(), getHeight());

        } else if (shape.equals("triangle")) {
            g2.setColor(Color.GREEN);
            int x[] = {getWidth()/2, 0, getWidth()};
            int y[] = {0, getHeight(), getHeight()};
            g2.fillPolygon(x, y, 3);

        } else if (shape.equals("diamond")) {
            g2.setColor(Color.YELLOW);
            int x[] = {getWidth()/2, 0, getWidth()/2, getWidth()};
            int y[] = {0, getHeight()/2, getHeight(), getHeight()/2};
            g2.fillPolygon(x, y, 4);

        } else if (shape.equals("arc")) {
            g2.setColor(Color.MAGENTA);
            g2.fillArc(0, 0, getWidth(), getHeight(), 0, 180);

        } else if (shape.equals("ellipse")) {
            g2.setColor(Color.BLUE);
            g2.fillOval(0, 0, getWidth(), getHeight()/2);

        } else if (shape.equals("square")) {
            g2.setColor(Color.RED);
            g2.fillRect(0, 0, getWidth(), getHeight());

        } else if (shape.equals("semi")) {
            g2.setColor(Color.GRAY);
            g2.fillArc(0, 0, getWidth(), getHeight(), 0, 180);
        }

        super.paintComponent(g); // draw text
    }
}

class ShapeFrame extends JFrame {

    ShapeFrame() {

        setTitle("Shape Buttons");
        setSize(500, 500);
        setLayout(new GridLayout(5, 2, 10, 10));

        add(new ShapeButton("Circle", "circle"));
        add(new ShapeButton("Oval", "oval"));
        add(new ShapeButton("RoundRect", "round"));
        add(new ShapeButton("Rectangle", "rect"));
        add(new ShapeButton("Triangle", "triangle"));
        add(new ShapeButton("Diamond", "diamond"));
        add(new ShapeButton("Arc", "arc"));
        add(new ShapeButton("Ellipse", "ellipse"));
        add(new ShapeButton("Square", "square"));
        add(new ShapeButton("SemiCircle", "semi"));

        setVisible(true);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
    }
}

public class NEWMAIN {
    public static void main(String[] args) {
        new ShapeFrame();
    }
}
```
Output: <img width="1426" height="1005" alt="Screenshot 2026-04-27 140619" src="https://github.com/user-attachments/assets/2aacbf1c-0470-4993-be4a-f00ad49968fd" />

ASSIGNMENT 16: Write a Java program to demonstrate multithreading using the Thread class.
'''
/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 */

package com.mycompany.mavenproject1;

/**
 *
 * @author HP
 */
class D extends Thread  {
    @Override
    public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("A class: " + i);
        }
    }
}

class E extends Thread {
     @Override
     public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("B class: " + i);
        }
    }
}

class F extends Thread {
    @Override
    public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("C class: " + i);
        }
    }
}

public class MainB {
    public static void main(String[] args) {
        D o1 = new D();
        E o2 = new E();
        F o3 = new F();

        o1.start();
        o2.start();
        o3.start();
    }
}

'''
Output: <img width="447" height="802" alt="Screenshot 2026-04-29 001538" src="https://github.com/user-attachments/assets/cdac4b16-094c-4dba-9abb-6250e75594c2" />

Assignment 17:Write a Java program to demonstrate method execution using multiple classes (without multithreading).]
'''
/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 */

package com.mycompany.mavenproject1;

/**
 *
 * @author HP
 */
class D extends Thread  {
    @Override
    public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("A class: " + i);
        }
    }
}

class E extends Thread {
     @Override
     public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("B class: " + i);
        }
    }
}

class F extends Thread {
    @Override
    public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("C class: " + i);
        }
    }
}

public class MainB {
    public static void main(String[] args) {
        D o1 = new D();
        E o2 = new E();
        F o3 = new F();

        o1.start();
        o2.start();
        o3.start();
    }
}

'''
Output:<img width="485" height="761" alt="Screenshot 2026-04-29 002512" src="https://github.com/user-attachments/assets/d4e1ceec-8f59-477e-999d-c60f0bbb0a72" />

Assignment 18: Write a Java program to demonstrate multithreading using the Runnable interface.
'''
/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Main.java to edit this template
 */

/**
 *
 * @author HP
 */
class AA implements Runnable {
    @Override
    public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("A class: " + i);
        }
    }
}

class BB implements Runnable {
     @Override
     public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("B class: " + i);
        }
    }
}

class CC implements Runnable {
    @Override
    public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("C class: " + i);
        }
    }
}

public class MainC {
    public static void main(String[] args) {
        AA o1 = new AA();
        BB o2 = new BB();
        CC o3 = new CC();

        Thread t1 = new Thread(o1);
        Thread t2 = new Thread(o2);
        Thread t3 = new Thread(o3);

        t1.start();
        t2.start();
        t3.start();
    }
}
'''
Output: <img width="463" height="687" alt="Screenshot 2026-04-29 003020" src="https://github.com/user-attachments/assets/980995c6-a8b2-415d-9075-6aea4b3a2b2a" />

Assignment 19: Write a Java program to demonstrate multithreading using the Runnable interface with thread scheduling control.
'''
class TaskA implements Runnable {
    @Override
    public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("A class: " + i);
            try {
                Thread.sleep(5);
            } catch (Exception e) {}
        }
    }
}

class TaskB implements Runnable {
    @Override
    public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("B class: " + i);
            try {
                Thread.sleep(5);
            } catch (Exception e) {}
        }
    }
}

class TaskC implements Runnable {
    @Override
    public void run() {
        for (int i = 1; i <= 100; i++) {
            System.out.println("C class: " + i);
            try {
                Thread.sleep(5);
            } catch (Exception e) {}
        }
    }
}

public class MainD {
    public static void main(String[] args) {
        TaskA o1 = new TaskA();
        TaskB o2 = new TaskB();
        TaskC o3 = new TaskC();

        Thread t1 = new Thread(o1);
        Thread t2 = new Thread(o2);
        Thread t3 = new Thread(o3);

        t1.start();
        t2.start();
        t3.start();
    }
}
'''
Output:<img width="496" height="727" alt="Screenshot 2026-04-29 003603" src="https://github.com/user-attachments/assets/68c7a1c9-4717-4dc0-bcb7-1e1c47983962" />

Assignment 20: Write a Java program to create a simple Paint/Drawing Application using Swing (JFrame, mouse events, and graphics)
'''
/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Main.java to edit this template
 */

/**
 *
 * @author HP
 */
import java.awt.Color;
import java.awt.Graphics;

public class MainZ extends javax.swing.JFrame {
    Graphics G;

    public MainZ() {
        initComponents();
        G = this.getGraphics();
    }

    @SuppressWarnings("unchecked")
    private void initComponents() {

        jButton1 = new javax.swing.JButton();
        jButton2 = new javax.swing.JButton();
        jButton3 = new javax.swing.JButton();
        jButton4 = new javax.swing.JButton();
        jSlider1 = new javax.swing.JSlider();

        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);

        addMouseMotionListener(new java.awt.event.MouseMotionAdapter() {
            public void mouseDragged(java.awt.event.MouseEvent evt) {
                formMouseDragged(evt);
            }
        });

        jButton1.setText("Red");
        jButton1.addActionListener(evt -> jButton1ActionPerformed(evt));

        jButton2.setText("Black");
        jButton2.addActionListener(evt -> jButton2ActionPerformed(evt));

        jButton3.setText("Blue");
        jButton3.addActionListener(evt -> jButton3ActionPerformed(evt));

        jButton4.setText("Magenta");
        jButton4.addActionListener(evt -> jButton4ActionPerformed(evt));

        jSlider1.setMinimum(5);
        jSlider1.setMaximum(50);
        jSlider1.setValue(10);

        javax.swing.GroupLayout layout = new javax.swing.GroupLayout(getContentPane());
        getContentPane().setLayout(layout);

        layout.setHorizontalGroup(
            layout.createParallelGroup(javax.swing.GroupLayout.Alignment.LEADING)
            .addGroup(layout.createSequentialGroup()
                .addContainerGap()
                .addComponent(jButton4)
                .addGap(18, 18, 18)
                .addComponent(jButton3)
                .addGap(18, 18, 18)
                .addComponent(jButton2)
                .addGap(18, 18, 18)
                .addComponent(jButton1)
                .addContainerGap())
            .addComponent(jSlider1, javax.swing.GroupLayout.DEFAULT_SIZE, 400, Short.MAX_VALUE)
        );

        layout.setVerticalGroup(
            layout.createSequentialGroup()
                .addComponent(jSlider1, javax.swing.GroupLayout.PREFERRED_SIZE, javax.swing.GroupLayout.DEFAULT_SIZE, javax.swing.GroupLayout.PREFERRED_SIZE)
                .addGap(200)
                .addGroup(layout.createParallelGroup(javax.swing.GroupLayout.Alignment.BASELINE)
                    .addComponent(jButton1)
                    .addComponent(jButton2)
                    .addComponent(jButton3)
                    .addComponent(jButton4))
        );

        pack();
    }

    private void formMouseDragged(java.awt.event.MouseEvent evt) {
        G.fillOval(evt.getX(), evt.getY(), jSlider1.getValue(), jSlider1.getValue());
    }

    private void jButton1ActionPerformed(java.awt.event.ActionEvent evt) {
        G.setColor(Color.red);
    }

    private void jButton2ActionPerformed(java.awt.event.ActionEvent evt) {
        G.setColor(Color.black);
    }

    private void jButton3ActionPerformed(java.awt.event.ActionEvent evt) {
        G.setColor(Color.blue);
    }

    private void jButton4ActionPerformed(java.awt.event.ActionEvent evt) {
        G.setColor(Color.MAGENTA);
    }

    public static void main(String args[]) {
        java.awt.EventQueue.invokeLater(() -> new MainZ().setVisible(true));
    }

    private javax.swing.JButton jButton1;
    private javax.swing.JButton jButton2;
    private javax.swing.JButton jButton3;
    private javax.swing.JButton jButton4;
    private javax.swing.JSlider jSlider1;
}
'''
Output:<img width="561" height="378" alt="Screenshot 2026-04-29 004529" src="https://github.com/user-attachments/assets/78cd9f0c-6252-4e0b-94bd-c401559b087c" />

Assignment 22: Write a Java program to create a Graphical Calculator using Swing (JFrame and event handling).
'''
/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Main.java to edit this template
 */

/**
 *
 * @author HP
 */
import javax.swing.JOptionPane;

public class MainY extends javax.swing.JFrame {

    public MainY() {
        initComponents();
    }

    @SuppressWarnings("unchecked")
    private void initComponents() {

        jLabel1 = new javax.swing.JLabel();
        jLabel2 = new javax.swing.JLabel();
        jLabel3 = new javax.swing.JLabel();
        jLabel4 = new javax.swing.JLabel();

        jTextField1 = new javax.swing.JTextField(); // Input 2
        jTextField2 = new javax.swing.JTextField(); // Output
        jTextField5 = new javax.swing.JTextField(); // Input 1

        jButton1 = new javax.swing.JButton(); // Add
        jButton2 = new javax.swing.JButton(); // Sub
        jButton3 = new javax.swing.JButton(); // Mul
        jButton4 = new javax.swing.JButton(); // Div

        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);

        jLabel1.setText("CALCULATOR");
        jLabel2.setText("Input 1:");
        jLabel3.setText("Input 2:");
        jLabel4.setText("Output:");

        jButton1.setText("Addition");
        jButton2.setText("Subtraction");
        jButton3.setText("Multiplication");
        jButton4.setText("Division");

        // ADDITION
        jButton1.addActionListener(evt -> {
            try {
                double a = Double.parseDouble(jTextField5.getText());
                double b = Double.parseDouble(jTextField1.getText());
                jTextField2.setText((a + b) + "");
            } catch (Exception e) {
                JOptionPane.showMessageDialog(this, "Invalid Input!");
            }
        });

        // SUBTRACTION
        jButton2.addActionListener(evt -> {
            try {
                double a = Double.parseDouble(jTextField5.getText());
                double b = Double.parseDouble(jTextField1.getText());
                jTextField2.setText((a - b) + "");
            } catch (Exception e) {
                JOptionPane.showMessageDialog(this, "Invalid Input!");
            }
        });

        // MULTIPLICATION
        jButton3.addActionListener(evt -> {
            try {
                double a = Double.parseDouble(jTextField5.getText());
                double b = Double.parseDouble(jTextField1.getText());
                jTextField2.setText((a * b) + "");
            } catch (Exception e) {
                JOptionPane.showMessageDialog(this, "Invalid Input!");
            }
        });

        // DIVISION
        jButton4.addActionListener(evt -> {
            try {
                double a = Double.parseDouble(jTextField5.getText());
                double b = Double.parseDouble(jTextField1.getText());

                if (b == 0) {
                    jTextField2.setText("Cannot divide by 0");
                } else {
                    jTextField2.setText((a / b) + "");
                }
            } catch (Exception e) {
                JOptionPane.showMessageDialog(this, "Invalid Input!");
            }
        });

        javax.swing.GroupLayout layout = new javax.swing.GroupLayout(getContentPane());
        getContentPane().setLayout(layout);

        layout.setHorizontalGroup(
            layout.createParallelGroup(javax.swing.GroupLayout.Alignment.CENTER)
                .addComponent(jLabel1)
                .addGroup(layout.createSequentialGroup()
                    .addComponent(jLabel2)
                    .addComponent(jTextField5, 100, 100, 100))
                .addGroup(layout.createSequentialGroup()
                    .addComponent(jLabel3)
                    .addComponent(jTextField1, 100, 100, 100))
                .addGroup(layout.createSequentialGroup()
                    .addComponent(jLabel4)
                    .addComponent(jTextField2, 100, 100, 100))
                .addGroup(layout.createSequentialGroup()
                    .addComponent(jButton1)
                    .addComponent(jButton2)
                    .addComponent(jButton3)
                    .addComponent(jButton4))
        );

        layout.setVerticalGroup(
            layout.createSequentialGroup()
                .addGap(20)
                .addComponent(jLabel1)
                .addGap(10)
                .addGroup(layout.createParallelGroup()
                    .addComponent(jLabel2)
                    .addComponent(jTextField5))
                .addGap(10)
                .addGroup(layout.createParallelGroup()
                    .addComponent(jLabel3)
                    .addComponent(jTextField1))
                .addGap(10)
                .addGroup(layout.createParallelGroup()
                    .addComponent(jLabel4)
                    .addComponent(jTextField2))
                .addGap(20)
                .addGroup(layout.createParallelGroup()
                    .addComponent(jButton1)
                    .addComponent(jButton2)
                    .addComponent(jButton3)
                    .addComponent(jButton4))
                .addGap(20)
        );

        pack();
        setLocationRelativeTo(null); // center screen
    }

    public static void main(String args[]) {
        java.awt.EventQueue.invokeLater(() -> new MainY().setVisible(true));
    }

    // Variables
    private javax.swing.JButton jButton1, jButton2, jButton3, jButton4;
    private javax.swing.JLabel jLabel1, jLabel2, jLabel3, jLabel4;
    private javax.swing.JTextField jTextField1, jTextField2, jTextField5;
}
'''
Output: <img width="529" height="318" alt="Screenshot 2026-04-29 005057" src="https://github.com/user-attachments/assets/aac72fd6-f7cb-4c44-8203-89051a1c3463" />






