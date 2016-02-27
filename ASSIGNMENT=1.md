#.................. >>>NAME.......SOBIA 
#.................>>> ROLL NO....35
#..................>>> OOP ASSIGNMENT
##Q=1=== what is class in java?
 Ans=A class is nothing but a blueprint or a template for creating different objects which defines its properties and behaviors. Java class objects exhibit the properties and behaviors defined by its class. A class can contain fields and methods to describe the behavior of an object.

##Q=2===Difference between local  variable and class variable?
###  Ans=Local variables: 
 Variables defined inside methods, constructors or blocks are called local variables. The variable will be declared and initialized within the method and the variable will be destroyed when the method has completed.
## Class variables:
 Class variables are variables declared with in a class, outside any method, with the static keyword.

## Q=3=What is Constructor in java?
### Ans:
Constructor in java is a special type of method that is used to initialize the object.Java constructor is invoked at the time of object creation. It constructs the values i.e. provides data for the object that is why it is known as constructor.. Every class has a constructor.
If we do not explicitly write a constructor for a class the Java compiler builds a default constructor for that class.Each time a new object is created, at least one constructor will be invoked. The main rule of constructors is that they should have the same name as the class. A class can have more than one constructor.

## Q=4=What is getter and setter in java?
### Ans:
Getter and setter methods are used to retrieve and manipulate private variables in a different class. A "getter" method does as it name suggest, retrieves a the attribute of the same name. A setter method allows you to set the value of the attribute.

## Q=5=What is access modifiers in java?
### Ans:
Java provides a number of access modifiers to set access levels for classes, variables, methods and constructors. The four access levels are:                                                                  
 =1=Visible to the package. the default. No modifiers are needed.                                              
 =2=Visible to the class only (private).                                                                          
 =3=Visible to the world (public).                                                                               
 =4=Visible to the package and all subclasses (protected).

###  1=Default Access Modifier - No keyword:
 Default access modifier means we do not explicitly declare an access modifier for a class, field, method, etc.A variable or method declared without any access control modifier is available to any other class in the same package. The fields in an interface are implicitly public static final and the methods in an interface are by default public.
###  2= Private Access Modifier - private:
Methods, Variables and Constructors that are declared private can only be accessed within the declared class itself.Private access modifier is the most restrictive access level. Class and interfaces cannot be private.
###  3=Public Access Modifier - public:
A class, method, constructor, interface etc declared public can be accessed from any other class. Therefore fields, methods, blocks declared inside a public class can be accessed from any class belonging to the Java Universe.
###  4= Protected Access Modifier - protected:
Variables, methods and constructors which are declared protected in a superclass can be accessed only by the subclasses in other package or any class within the package of the protected members' class.The protected access modifier cannot be applied to class and interfaces. Methods, fields can be declared protected, however methods and fields in a interface cannot be declared protected.

## Q=6=Types of modifiers in java?
###Ans:
 Modifiers are keywords that you add to those definitions to change their meanings. The Java language has a wide variety of modifiers, including the following:                                                                          
             ========  1=Java Access Modifiers.                                                                         
             ========  2=Non Access Modifiers.
### 1=Access Control Modifiers:
               *=Private.
               *=Public.
               *=Protected.
### 2=Non Access Modifiers:
     *=The static modifier for creating class methods and variables.
     *=The final modifier for finalizing the implementations of classes, methods, and variables.





