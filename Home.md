# Class
class is user define data type. class have a two member 1st one is data and 2nd one is sub-routine(function & task).  
A data contains variable which referred as class '**Properties**'and sub-routine have task/function which referred as class '**Method**'. functions and tasks that operate on data. Both properties and method are treated as **Members** of the class.  
Class declaration does not occupy any memory, it only create a new data type.  
we can define a class in system-verilog inside a program ,module,package,or outside of any of any of these.



 **Class declaration Formate:-**  
 class your_class_name;  
 //Here : declare class properties  
 // Here : define class method (task and function)  
 endclass : your_class_name  

**example:-**  

class home;    //define class  
  //declare class properties       
     bit light;    
     int fan ;    
     logic door;    
 //define class method(task/function)    
 task open_electricity();     
     light=1;      
     fan=1;    
  endtask  
endclass  

From above example home is class and light ,fan, door is properties of class(home) and open_electricity is method of class.
  
  ## class handle & object:-

  **class handle:-**  
  
  As we know the class is a data type, Declaring class type variable is similar to declaring other variables.  
  A class variable such as home_1 below is only a name by which that object is know. it can hold the handle to an object of class home,  
 but until assigned with something it is always null . At this point , the class object does not exist yet 
 
    home home_1  
  the above statement shows the declaration of variable home_1 with the class home.
  In other words, variable home_1 can contain a handle to an instance of the class home.
   
 
