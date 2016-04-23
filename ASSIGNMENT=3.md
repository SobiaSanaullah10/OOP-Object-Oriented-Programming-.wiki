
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

super(int i);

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


## What are exixt  variable in Interface?

ANS:Variable exist in interface variables decleare in static and final by default:
### Public: 
Public for the accessibility across all the classes, just like the methods present in the interface

### Static: 
 Static as interface cannot have an object, the interfaceName.variableName can be used to reference it or directly the variableName in the class implementing it.

### Final:
Final  to make them constants. If 2 classes implement the same interface and you give both of them the right to change the value, conflict will occur in the current value of the var, which is why only one time initialization is permitted.