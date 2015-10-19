## Principle of oop:
 
principle of oop are as follows:

1.inheritance:

the process in which one object acquires all the properties of parent object is called inheritance. benefits of inheritance :

we can get method overridding(so run time pollymorphysm can be achived)

Code reuse ability.

Extends key word will be used for inheritance that means you are making a new class that derives from an existing class.

Types of inheritance :

there can be three types of inheritance:

1. single inheritance

Example

class Ag1{

int a=10;

void output(){

System.out.println("Ayesha");

}

}

class Ag extends Ag1{

int a=5;

void output(){

System.out.println("Bushra");

}

public static void main(String arg[]){

Ag1 obj=new Ag();

Ag1 ob=new Ag1();

obj. output();

ob.output();

System.out.println(ob.a);

System.out.println(obj.a);

}

}

2. multilevel inheritance:

Example:

class Circle{

int r = 10;

void calco(){

double ans = 23.14r*r;

System.out.println("radious = "+ans);

}

}

class saqure extends Circle{

void calc(){

double ans = 23.14rrr;

System.out.println("saqure = "+ans);

}

}

class ExtendExample extends saqure{

public static void main(String arg[]){

ExtendExample e = new ExtendExample();

e.calc();

e.calco();

}

}

3. hierarchical Example:

class Circle{

int r = 10;

void calco(){

double ans = 23.14r*r;

System.out.println("radious = "+ans);

}

}

class saqure extends Circle{

void calc(){

double ans = 23.14rrr;

System.out.println("saqure = "+ans);

}

}

class HextendExample extends Circle{

public static void main(String arg[]){

ExtendExample e = new ExtendExample();

e.calc();

e.calco();

}

}

2. Encapsulation :

the process of wrapping code and data togather into a single unit is called Ecapsulation.

We can create a fully encapsulated class in java by making all the data members of class private. Now we can use getter and setter methods to get and set the data in it.

Benefits of Encapsulation:

we can make the class read or write only by providing only setter and getter.

It provide control over data.

Example code:

public class Student1 {

private String name;

private int roll;

public String getName(){

return name;

}

public int getRoll(){

return roll;

}

class EnCaps{

public static void main(String arg[]){

Student1 s = new Student1();

s.setName("ayesha");

s.setRoll(02);

System.out.println("Name : "+s.getName());

System.out.println("Roll no : "+s.getRoll());

}

}

3. Polymorphysm :

The concept in which we can perform a single action by different ways is called polymorphysm. there are two types of polymorphysm in java.

1. compile time: 2. run time:

There are two types of polymorphism in java: compile time polymorphism and runtime polymorphism. We can perform polymorphism in java by method overloading and method overriding.