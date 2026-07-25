# Polymorphism
**Simple Definition**

Polymorphism means "one interface, many implementations." The same method call can execute different implementations depending on the actual object.

Or, even more simply:

"Polymorphism allows a base-class handle to access different derived-class objects, with the appropriate overridden method being called at runtime."

### Why do we need polymorphism?

Suppose you have different packet types:

Ethernet Packet
IP Packet
TCP Packet

Each packet has a display() method, but each displays different information.

Instead of writing separate code for each class, you can use one base-class handle and let polymorphism call the correct method automatically.

Example
     class Animal;

     virtual function void sound();
       $display("Animal Sound");
      endfunction

    endclass


    class Dog extends Animal;

      function void sound();
       $display("Dog Barks");
     endfunction

    endclass


    class Cat extends Animal;

      function void sound();
       $display("Cat Meows");
     endfunction

    endclass


   module tb;

     Animal a;

      initial begin

       a = new Dog();
       a.sound();

       a = new Cat();
       a.sound();

     end

    endmodule

Notice that the same statement:

a.sound();

produces different outputs depending on whether a points to a Dog or a Cat.
              Animal Handle (a)
                   |
                   v
             +---------+
             | Dog     |
             | sound() |
             +---------+ 

           a.sound() ---> Dog Barks


           Animal Handle (a)
                |
                v
           +---------+
           | Cat     |
           | sound() |
           +---------+

          a.sound() ---> Cat Meows


The handle type remains Animal, but the object type changes.

### Conditions for Polymorphism

Three things are required:

Inheritance
class Dog extends Animal;
Method overriding
function void sound();
Virtual method
virtual function void sound();

Without virtual, runtime polymorphism will not occur.

Real-Life Analogy

Think of a TV remote.

The same Power button performs different actions depending on the TV it controls.

Sony TV → Turns on Sony TV
Samsung TV → Turns on Samsung TV
LG TV → Turns on LG TV

The button is the same, but the behavior depends on the device.

Similarly, in polymorphism:

The method call is the same (a.sound()).
The executed method depends on the actual object (Dog or Cat).
Interview Answer (30 Seconds)

"Polymorphism means one interface with multiple implementations. In SystemVerilog, a base-class handle can point to different derived-class objects. When a virtual method is called through the base-class handle, the appropriate overridden method in the actual object is executed at runtime. This is called runtime polymorphism."