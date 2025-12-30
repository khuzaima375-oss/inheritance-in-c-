# inheritance-in-c-
Inheritance is an oop concept in which we derived one class from another class like child from parents
It mean we can access the properties and method of one class
the protected member can be accessible in child class
Its allow the code reusibility better program structure and overriding
It reduce the redundancy and improve the maintability
basic syntax of c# is as follow 
public class parent
{
public void show()
{
console.writeline("this is parent class ");
}
}
public class child:parent
{
public void show()
{
    console.writeline("this is child class ");
    }
      }
 parent is base class
 child is derived class
 : this sign is used to inherit the class
 Types of inheritance 
 1.. single inheritance 
 2... multilevel inheritance
 3... hierarical inheritance
** 1. single inheritance**
in which one child inherit from one parent 
**2. multilevel inheritance **
A class is derived from another derived class 
**3. hierarichal inheritance **
in which multiple child classes can be derived from parent class

**Note:muliple inheritance not exist in c#**


****
