# Class
class is user define data type. class have a two member 1st one is data and 2nd one is sub-routine(function & task).  
A data contains variable which referred as class '**Properties**'and sub-routine have task/function which referred as class '**Method**'. functions and tasks that operate on data. Both properties and method are treated as **Members** of the class.  
Class declaration does not occupy any memory, it only create a new data type.  
we can define a class in system-verilog inside a program ,module,package,or outside of any of these.

**Class declaration syntax:-**  

     class class_name;   
      //Here : declare class properties  
       // Here : define class method (task and function)    
    endclass : class_name    

**example:-**  


    class home;    //define class  

      //declare class properties       
       bit light;    
       int fan ;    
         

    //define class method(task/function)    
    task open_electricity();     
       light=1;      
       fan=1;    
     endtask  
    endclass  

From above example home is class and light ,fan, door is properties of class(home) and open_electricity is method of class.
  
## class handle & object:-

**Class Instance / handle:-**  
  
As we know the class is a data type, Declaring class type variable is similar to declaring other variables.  
A class variable such as home_1 below is only a name by which that object is know. it can hold the handle to an object of class home, but until assigned with something it is always null . At this point, the class object does not exist yet 

**syntax**

`home home_1`  

The above statement shows the declaration of variable home_1 with the class home. In other words, variable home_1 can contain a handle to an instance of the class home.  

**class object :-**  

A class defines a data type. An object is an instance of that class. An object is used by first declaring a variable of that class type  
(that holds an object handle) and then creating an object of that class (using the new function) and assigning it to the variable.  

**syntax**

`home_1=new();`
  
The above statement will create an object and assign its handle to home_1. We can create a object in either 2 step or 1 step also.  
 
**for 2 step creation :-**  
Step -1 declare handle -> home home_1;  
Step -2 create object -> home= new();   

**for 1 step creation :-**  
step 1- handle and create object -> home home_1 =new();  

**creating an object :-**  
 
**example:-**  
In below example we create home_1 variable to hold an oblect handle and at this step there is no object is created so initial value of home_1 is null.  
Then home_1 is created as object with help of new() function then home_1 have a memory.  


    class home;   //define class  
   
      //declare class properties  
       bit light;  
       int fan;  
         
   
      //define class method(task/function)  
      task open_electricity();  
         light=1;  
         fan=1;  
      endtask  
     endclass  
   
    module check_electricity;  
       initial begin  
         home home_1;   //creating handle  
         home_1=new();   //Creating Object for the Handle  
       end  
     endmodule 

**Accessing class properties and methods :-**  

With the help of ' **.** ' to access class properties and method .Class properties and methods can be accessed by using object names followed by property or method name.  

     home_1.light=1;  // access the class propertie  

     home_1.open_electricity    //access the class method  

**GitHub lab code** :https://github.com/Nitish1371/oops/blob/main/class/class.sv  

**GitHub lab output** :https://github.com/Nitish1371/oops/blob/main/class/class_op.log

## Class constructor :-  
The new function is called as class constructor.On calling the new method it allocates the memory and returns the address to the class handle.contructing an object allocate the space in the memory needed to hold the properties of an object.  

## this keyword :-  

To refer to class properties or methods of the current class instance, this keyword is used. In simple terms, this keyword is a handle of the current class object. It shall be used only in non-static class methods.The this keyword resolves the ambiguity of a compiler when class properties and arguments passed to class methods are the same.If parent class properties and child class properties is same then use of this keyword we access the child class properties.  

**syntax:-**  

     this.<base_class_member>;      // It has to be used in derived class  

**snnipet :-**  


    class home;
     bit light;
     int fan;
  
      function new (bit light, int fan);
        this.fan = fan;
        this.light =light;
      endfunction
 
     endclass
 
     module class_example;
       initial begin
          home home_1 = new(1,1);
          $display("Value of light = %0h, fan = %0h",home_1.light,home_1.fan);
       end
     endmodule  

From above example we can see that,fan & light is parent as well as child class properties but using of this keyword we access the child class properties. 

GitHub lab code :-https://github.com/Nitish1371/oops/blob/main/this/this.sv  
GitHub lab output :-https://github.com/Nitish1371/oops/blob/main/this/this_op.log
## super keyword :-  

The super keyword is used in a child or derived class to refer to class members of base class.Parent class members are overridden by its derived class on access by child class handle if both class members have the same name for class properties and methods. To refer to base class members in such a context, the super keyword is useful.  

**syntax :-**  

     super.<base_class_member>;      // It has to be used in derived class
 
**example**  


       class a;    // parent class
         int delay=5;  
       endclass  
   
     class b extends a;   //class a inherit with class b
         int result;
         int delay=10;
       function void  print();
           result = super.delay;    //super keyword is use to access the parent properties
       endfunction
      endclass

      module super_ex;
        initial begin
          b b_1 = new();      // class handle & object declaration
          b_1.print();         //access class method print
         $display("result = %0d",b_1result);
        end
      endmodule  

From above example we can see that delay is parent as well as child class properties but using super keyword we access the parent class properties and output of above example is **result = 5**

## extern keyword :-  

An extern method provides a facility for class methods to define them outside of the class body.If the method definition is lengthy (many lines of code inside a method), the extern method provides better readability and cleaner implementation of the class.  
An extern keyword is used for method declaration and a class name with a scope resolution operator is used for method definition.   
  1-Method definition and declaration should have the same number of argument lists, data types, and argument names.  
  2-For the extern function return type should be the same if used  

**syntax:-**  

     //method declaration - extern indicates out-of-body declaration
     
     extern function <function_name>;
     extern task <task_name>;  
    
     //method implementation outside class body using  scope resolution operator  

     function <class_name>::<function_name>;
     task <class_name>::<task_name>;
      
 



