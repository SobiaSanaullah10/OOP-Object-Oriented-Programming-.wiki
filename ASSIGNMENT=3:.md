#.................. >>>NAME.......SOBIA 
#.................>>> ROLL NO....35
#..................>>> OOP ASSIGNMENT=3:


# QUESTION = 1:Code.
##Abstract Class: 

package abstract;

public abstract class A{

public int a=5;

public A(int a){

this.a=a;

system.out.print\n(a);

} 

public class B extend A{

public B(int i){

super(i);

system.out.print\n("This is a B class " );

}

}

public static void main(String args[]) {

public B obj=new B(5);

}

}
## Interface class:

public interface A {

public int salary(int s);

public int Employee(int e);

public void home();

}

public class B implements A{

@Override

public int salary(int s){

    return s;
}
@Override

public int Employee (int e){

    return e;
}

@Override

 public void home(){

    System.out.println("This is a home");

 }

public static void main(String[] args){

    B obj=new B();

    obj.salary(200000);

    obj.Employee(5);
}

}

# QUESTION =2:
## What are exist  variable in Interface?

ANS:Variable exist in interface variables decleare in static and final by default:
### Public: 
Public for the accessibility across all the classes, just like the methods present in the interface

### Static: 
 Static as interface cannot have an object, the interfaceName.variableName can be used to reference it or directly the variableName in the class implementing it.

### Final:
Final  to make them constants. If 2 classes implement the same interface and you give both of them the right to change the value, conflict will occur in the current value of the var, which is why only one time initialization is permitted.
# QUESTION =3:
## Difference between Abstract class and Interface.?
## ANS:
### Abstract Class:
1:Abstract class can have abstract and non-abstractmethods.

2:Abstract class doesn't support multiple inheritance.
 
3:Abstract class can have final, non-final, static and non-static variables.
 
4:Abstract class can have static methods, main method and constructor.

5:Abstract class can provide the implementation of interface.

6:The abstract keyword is used to declare abstract class.

Example:

public abstract class Shape{

public abstract void draw();

}
### Interface:
1:Interface can have only abstract methods.

2:Interface supports multiple inheritance.

3:Interface has only static and final variables.

4:Interface can't have static methods, main method or constructor.

5:Interface can't provide the implementation of abstract class.

6:The interface keyword is used to declare interface.

Example:

public interface Drawable{

void draw();

}

