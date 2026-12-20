PROGRAM1:
class MatrixAddition {
    public static void main(String[] args) {

        int[][] A = {
            {1, 2},
            {3, 4}
        };

        int[][] B = {
            {5, 6},
            {7, 8}
        };

        int[][] C = new int[2][2];

        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++) {
                C[i][j] = A[i][j] + B[i][j];
            }
        }

        System.out.println("Sum of two matrices:");

        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++) {
                System.out.print(C[i][j] + " ");
            }
            System.out.println();
        }
    }
}

PROGRAM 2:
class Stack {
int[] stack = new int[10];
int top = -1;

// Push an element into the stack
void push(int value) {
if (top == 9) {
System.out.println(&quot;Stack Overflow&quot;);
} else {
top++;
stack[top] = value;
System.out.println(value + &quot; pushed into stack&quot;);
}
}

// Pop an element from the stack
int pop() {
if (top == -1) {
System.out.println(&quot;Stack Underflow&quot;);
return -1;
} else {
int value = stack[top];
top--;
return value;
}
}

// Display the top element
void peek() {
if (top == -1) {
System.out.println(&quot;Stack is empty&quot;);
} else {
System.out.println(&quot;Top element: &quot; + stack[top]);
}
}

// Display all elements
void display() {
if (top == -1) {
System.out.println(&quot;Stack is empty&quot;);
} else {
System.out.println(&quot;Stack elements:&quot;);
for (int i = top; i &gt;= 0; i--) {
System.out.println(stack[i]);
}
}
}
}

public class StackDemo {
public static void main(String[] args) {

Stack s = new Stack();

// Push operations

s.push(10);
s.push(20);
s.push(30);
s.push(40);

// Display stack
s.display();

// Peek operation
s.peek();

// Pop operation
System.out.println(&quot;Popped element: &quot; + s.pop());

// Display after pop
s.display();

// Peek again
s.peek();
}
}
PROGRAM 3:
import java.util.Scanner;

class Student {
String USN;
String Name;
String Branch;
String Phone;

Student(String usn, String name, String branch, String phone) {
USN = usn;
Name = name;
Branch = branch;
Phone = phone;
}

void display() {
System.out.println(USN + &quot;\t&quot; + Name + &quot;\t&quot; + Branch + &quot;\t&quot; + Phone);
}
}

public class StudentDemo {
public static void main(String[] args) {
Scanner sc = new Scanner(System.in);

System.out.print(&quot;Enter number of students: &quot;);
int N = sc.nextInt();

Student[] students = new Student[N];

for (int i = 0; i &lt; N; i++) {
System.out.println(&quot;\nEnter details of Student &quot; + (i + 1));

System.out.print(&quot;Enter USN: &quot;);
String usn = sc.next();

System.out.print(&quot;Enter Name: &quot;);
String name = sc.next();

System.out.print(&quot;Enter Branch: &quot;);
String branch = sc.next();

System.out.print(&quot;Enter Phone: &quot;);
String phone = sc.next();

students[i] = new Student(usn, name, branch, phone);
}

System.out.println(&quot;\n----------------------------------------------------------&quot;);
System.out.println(&quot;USN\t\tName\tBranch\tPhone&quot;);
System.out.println(&quot;----------------------------------------------------------&quot;);

for (int i = 0; i &lt; N; i++) {
students[i].display();
}

sc.close();
}

}
PROGRAM4:
class Shape {
void draw() {
System.out.println("Drawing a shape");
}

void erase() {
System.out.println("Erasing a shape");
}
}

class Circle extends Shape {
@Override
void draw() {
System.out.println("Drawing a Circle");
}

@Override
void erase() {
System.out.println("Erasing a Circle");
}
}

class Triangle extends Shape {
@Override
void draw() {
System.out.println("Drawing a Triangle");

}

@Override
void erase() {
System.out.println("Erasing a Triangle");
}
}

class Square extends Shape {
@Override
void draw() {
System.out.println("Drawing a Square");
}

@Override
void erase() {
System.out.println("Erasing a Square");
}
}

public class Main {
public static void main(String[] args) {
Shape s;

Circle c = new Circle();
Triangle t = new Triangle();
Square sq = new Square();

s = c;
s.draw();

s.erase();

s = t;
s.draw();
s.erase();

s = sq;
s.draw();
s.erase();
}
}
PROGRAM 5:
import java.util.Scanner;

interface Resizable {
void resizeWidth(int width);
void resizeHeight(int height);
}

class Rectangle implements Resizable {
int width, height;

Rectangle(int width, int height) {
this.width = width;
this.height = height;
}

public void resizeWidth(int width) {
this.width = width;
}

public void resizeHeight(int height) {
this.height = height;
}

void display() {
System.out.println(&quot;Width: &quot; + width);
System.out.println(&quot;Height: &quot; + height);
}

}

public class Main {
public static void main(String[] args) {
Scanner sc = new Scanner(System.in);

System.out.print(&quot;Enter original width: &quot;);
int w = sc.nextInt();

System.out.print(&quot;Enter original height: &quot;);
int h = sc.nextInt();

Rectangle r = new Rectangle(w, h);

System.out.println(&quot;Original Rectangle:&quot;);
r.display();

System.out.print(&quot;Enter new width: &quot;);
int newWidth = sc.nextInt();

System.out.print(&quot;Enter new height: &quot;);
int newHeight = sc.nextInt();

r.resizeWidth(newWidth);
r.resizeHeight(newHeight);

System.out.println(&quot;Resized Rectangle:&quot;);
r.display();

sc.close();

}
}
PROGRAM 6:
Addition.java

package mypack;

import java.util.Scanner;

public class Addition {
public void add() {
Scanner sc = new Scanner(System.in);

System.out.print(&quot;Enter first number: &quot;);
int a = sc.nextInt();

System.out.print(&quot;Enter second number: &quot;);
int b = sc.nextInt();

int sum = a + b;

System.out.println(&quot;Sum = &quot; + sum);
}
}
Step 2: Import the package into another class

TestPackage.java

import mypack.Addition;

public class TestPackage {
public static void main(String[] args) {

Addition obj = new Addition();

obj.add();
}
}

Step 3: Directory Structure
Project
│
├── mypack
│ └── Addition.java
│
└── TestPackage.java

Step 4: Compilation and Execution
javac -d . mypack/Addition.java
javac TestPackage.java
java TestPackage
PROGRAM 7:
import java.util.Scanner;

// User-defined exception
class DivisionByZero extends Exception {
DivisionByZero(String msg) {
super(msg);
}
}

class Main {
public static void main(String[] args) {

Scanner sc = new Scanner(System.in);

try {
System.out.print(&quot;Enter numerator: &quot;);
int a = sc.nextInt();

System.out.print(&quot;Enter denominator: &quot;);
int b = sc.nextInt();

if (b == 0) {
throw new DivisionByZero(&quot;Cannot divide by zero&quot;);
}

int result = a / b;
System.out.println(&quot;Result = &quot; + result);
}

catch (DivisionByZero e) {
System.out.println(&quot;Exception: &quot; + e.getMessage());
}

finally {
System.out.println(&quot;Finally block is executed&quot;);
}
}
}
PROGRAM 8:
class MyThread extends Thread {

// Constructor
MyThread() {
super(); // Calls the Thread class constructor
System.out.println(&quot;Child thread created&quot;);
}

// run() method
public void run() {
for (int i = 1; i &lt;= 5; i++) {
System.out.println(&quot;Child Thread: &quot; + i);
}
}
}

public class ThreadDemo {
public static void main(String[] args) {

// Creating child thread object
MyThread t = new MyThread();

// Starting child thread
t.start();

// Main thread execution
for (int i = 1; i &lt;= 5; i++) {
System.out.println(&quot;Main Thread: &quot; + i);
}
}
}
PROGRAM 9:
import java.util.Scanner;

enum Department {
CSE, ISE, ECE, MECH
}

public class EnumDemo {
public static void main(String[] args) {

Scanner sc = new Scanner(System.in);

System.out.print(&quot;Enter Department (CSE, ISE, ECE, MECH): &quot;);
String input = sc.nextLine();

// Convert String into Enum constant
Department dept = Department.valueOf(input.toUpperCase());

System.out.println(&quot;Selected Department: &quot; + dept);

sc.close();
}
}
