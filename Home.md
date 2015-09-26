# Modifiers in java.
     A modifier is a keyword placed in a class, methods, or variable declaration the changes how it operates.
# Types of modifiers.
    There are two types of modifiers in java.
### Access modifier.
###  non-access modifier.
# Access modifier.
        The access modifiers in java specifies accessibility (scope) of a data member method, constructor or class.
### None (visible to the package by default).
### Private (visible to class only).
### Public(visible to the world).
# Non access modifier.
         Java provides a number of non-access modifiers to achieve many other functionalities.
### Static.
          The STATIC modifier for creating class methods and variables.
### Final.
          The final modifier for finalizing the implementations of classes, methods, and variables.
### Abstract.
          The abstract modifier for creating abstract classes and methods.
### Synchronized.
          The synchronized and volatile modifiers, which are used for threads.
# What is constructors in java?
          Every class has a constructors. If we do not explicitly write a constructor for a class the java compiler builds a default constructor for that class.
           Each time a new object is created at least one constructor will be invoked. The main rule of constructor is that they should have the same name as the class. A class have more than one constructors.
### Example of constructor.

Public class puppy {
     Public puppy () {


     }
     Public puppy (string, name){
      // This is a constructor has one parameter name
     }
}
