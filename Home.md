# Class
class is user define data type. class have a two member 1st contains variable which referred as class '**Properties**'and sub-routine have task/function which referred as class '**Method**'. Both properties and method are treated as **Members** of the class. Class declaration does not occupy any memory, it only create a new data type.we can define a class in system-verilog inside a module or outside of module.

**Class declaration syntax:-**  

     class class_name;   
      //Here : declare class properties  
       // Here : define class method (task and function)    
    endclass     

**code snippet**  


    class home;    //define class  

      //declare class properties       
       bit light;    
       int fan ;
       string switch;    
         

    //define class method(task/function)    
    task open_electricity();     
       switch = "ON"
       $display("switch is %s so electricity is open",switch);
       endtask  
    endclass  

From above code home is class and light ,fan, switch is properties of class(home) and open_electricity is method of class.  

### Class Instance / handle
  
As we know the class is a data type, Declaring class type variable is similar to declaring other variables.  
A class variable such as h1 below is only a name by which that object is know. it can hold the handle to an object of class home, but until assigned with class constructor (new function) it is always null . At this point, the class object does not exist yet 

**syntax**

`home h1`  

The above statement shows the declaration of variable h1 with the class home. In other words, variable h1 can contain a handle to an instance of the class home.  

 **code snippet**  
   
     class home;    //define class
   
     //declare class properties
      bit light;
      int fan ;
      string switch;
  
      //define class method(task/function)
       task open_electricity();
        switch = "ON";
        $display("switch is %s so electricity is open",switch);
        endtask
     endclass
 
     module tb;
     home h1;
     initial begin
      if (h1==null)
      $display("object is empty");
      else
        $display("object is not empty");
      end
     endmodule
  
 
**output :**  
In above code we create a handle h1 for class home and check it is null or not .On the below fig we can see that handle is null .

![handle drawio](https://user-images.githubusercontent.com/110447489/191431592-ea137dc8-5f18-4271-89ef-bd4970a69839.png)


  

### class object 

 An object is an instance of that class. An object is used by first declaring a variable of that class type  
(that holds an object handle) and then creating an object of that class (using the new function) and assigning it to the variable.  
In simple way if we create an object then we assign a memory for that handle of the class.  

**syntax**

`h1=new();`
  
The above statement will create an object and assign to handle h1. We can create a object in either 2 step or 1 step also.  
 
**for 2 step creation :-**  
Step -1 declare handle -> home h1;  
Step -2 create object -> h1= new();   

**for 1 step creation :-**  
step 1- handle and create object -> home h1 =new();  

**code snippet**  
 
      class home;    //define class
  
      //declare class properties
       bit light;
       int fan ;
       string switch;
  
      //define class method(task/function)
      task open_electricity();
       switch = "ON";
       $display("switch is %s so electricity is open",switch);
      endtask
     endclass
 
    module tb;
    home h1;
    initial begin
      h1=new();
       if (h1==null)
        $display("object is empty");
        else
         $display("object is not empty");
      end
    endmodule  

**output :**  
 On below fig we can see that after create an object we assign a memory to class handle so it display object is not empty.

![n object drawio](https://user-images.githubusercontent.com/110447489/191432764-4106e304-4f50-4836-b933-addcaa2d7af7.png)




### Class constructor :   
  
The new() function is called as class constructor .On calling the new() it allocates the memory and returns the address to the class handle. Contructing an object allocate the space in the memory needed to hold the properties of an object.  

**syntax :-**  
           
`<class_handle_name> = new();


**Accessing class properties and methods :-**  

With the help of ' **.** ' to access class properties and method .Class properties and methods can be accessed by using object names followed by property or method name.  

     home_1.light=1;  // access the class propertie  

     home_1.open_electricity    //access the class method  

**code snippet:-**  

     class home;   //define class
  
      //declare class properties
      bit light;
      int fan;
      string switch;
 
      //define class method(task/function)
      task open_electricity();
       switch = "ON";
       $display("switch is %0s so electricity is open",switch);
      endtask
     endclass
 
     module check_electricity;
     initial begin
       home h1;   //creating handle
       h1=new();   //Creating Object for the Handle
       h1.light=1;   // access the properties
       h1.fan=1;
       h1.open_electricity;  //access the method
       $display("light is %0d(ON) and fan is also %0d(ON)",h1.light,h1.fan);
      end
     endmodule

On above code home is class .They have properties and method. then here create a handle h1 for class home and the create a object using new() function the access the class properties by h1.light and h1.fan and access the class method by h1.display   

**output :**  
In below fig we see that access the properties and give the value of light =1 and fan =1 it print the light is 1 and fan is also 1.
 
![class drawio](https://user-images.githubusercontent.com/110447489/191433313-d318ba0c-e28d-4fe5-9046-d13cdee6033e.png)



**GitHub lab code** 
**GitHub lab output** 

  

## this keyword :-  

The this keyword resolves the ambiguity of a compiler when class properties and arguments passed to class methods are the same. In simple terms, this keyword is a handle of the current class object. It shall be used only in non-static class methods .  

**syntax:-**  

     this.<base_class_member>;      // It has to be used in derived class  

** code snnipet :-**  


     class base_class;
  
      string fan ="OFF" ; //
      string switch="OFF"; //
  
     function void open_electricity();
       string fan="ON";
       string switch="ON";
       this.fan=fan;
       this.switch=switch;
       $display("Inside class method :- switch is %0s that's why fan is %0s",switch,fan);
     endfunction
 
    endclass
 
     module check_electricity;
       base_class b1;
       initial begin
       b1=new();
       b1.open_electricity;
       $display("Outside class :- switch is %0s that's why fan is %s",b1.switch,b1.fan);
      end
     endmodule


From above example we can see that, fan & switch is class properties and argument of function is same and we assign fan to fan but using this keyword it is differentiate. 

**output :**  
In this code we mention the this keyword before the fan and switch then he print the value switch is ON and fan is also ON inside the class as well as outside the class.  

  
![this drawio](https://user-images.githubusercontent.com/110447489/191324233-30b9bf40-2a32-455d-b728-aa77b804a1e8.png)


GitHub lab code  
GitHub lab output 

**what happned if do not use the this keyword:-**  

If did not mention the this keyword before assigning the fan to fan or switch to switch then inside the method the it display the overwrite value of properties but outside the class it display the default or given value of properties.   

**code snippet :**  

       class base_class;      //define class
  
         string fan ="OFF" ; //define class properties
         string switch="OFF"; //
 
         function void open_electricity();
          string fan="ON";
          string switch="ON";
          fan=fan;
          switch=switch;
          $display("Inside class method :- switch is %0s that's why fan is %0s",switch,fan);
        endfunction
 
      endclass
 
      module check_electricity;
      base_class b1;
 
      initial begin
       b1=new();
       b1.open_electricity;
       $display("Outside class :- switch is %0s that's why fan is %s",b1.switch,b1.fan);
      end
 
     endmodule

**output :**  
On the below fig we can see that if we did not mention the this keyword then it display inside method switch is ON that's why fan is ON but outside the class it display the switch is OFF that's why fan is OFF,

![without_this drawio](https://user-images.githubusercontent.com/110447489/191326084-86f844d7-5003-4802-97b2-83132adc6bbc.png)

## super keyword :-  

The super keyword is used in a child or derived class to refer to class members of parent class. If the method of the parent class is overridden in the child class, then using the ‘super’ keyword parent class method can be accessed from the child class if both class members have the same name for class properties and methods.   

**syntax :-**  

     super.<base_class_member>;      // It has to be used in derived class
 
** code snippet**  

       class base_class;
        string fan,switch;
 
        function void display();
         switch="ON";
         $write("switch is %s " ,switch);
        endfunction
       endclass

       class sub_class extends base_class;
        string fan="ON";
        function void display();
         super.display;
         $write(" that's why fan is %s  \n" ,fan);
        endfunction 
       endclass

       sub_class s1;

      module super_ex;
      initial begin
       s1 =new();
       s1.display;
      end
     endmodule

**output :**   
On below fig we can see that it display the parent class method and child class method by using the child class handle so  it display the switch is ON that's why fan is also ON and it display the single line because here use the $write .

![super drawio](https://user-images.githubusercontent.com/110447489/191433547-bc0ce3ef-8169-48ea-8002-60426fc2c051.png)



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
      

**code snippet :-**  

       class home;
        string switch;
        string fan = "OFF";
        extern function void display();
       endclass
 
       function void home::display();
        string switch="OFF";
        $display("The switch is %0s that's why fan is %0s",fan,switch);
       endfunction
 
       module extern_example;
        home h;
        initial begin
         h=new();
         h.display;
        end
       endmodule 

**output :**  
Here class method is define the outside the class but after access it by using class handle it display the switch is OFF that's why fan is also OFF.


  
![extern drawio](https://user-images.githubusercontent.com/110447489/191433670-df759d0a-2232-4b8c-abc0-b1903541a65a.png)



 



