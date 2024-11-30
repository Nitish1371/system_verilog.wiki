### deep copy

          class p ;  
            int a=1;  
            int b=2;  
          endclass  

        class c;  
           int d=3;  
           int e=4;  
           p p1;  
  
        function new();  
          p1 =new();  
         endfunction  
  
        function void copy(c c1);  
             this.d =c1.d;  
             this.e=c1.e;  
             this.p1.a=c1.p1.a;  
             this.p1.b=c1.p1.b;  
        endfunction  
  
       endclass  

       module tb;  
           c c2,c3;  
          initial begin  
            c2=new();  
            c3=new();  
            c3.copy(c2);  
            $display("a=%0d b=%0d d=%0d e=%0d",c3.p1.a,c3.p1.b,c3.d,c3.e);  
            $display("a=%0d b=%0d d=%0d e=%0d",c2.p1.a,c2.p1.b,c2.d,c2.e);  
            c3.d=6;  
            c2.e=7;  
             $display("a=%0d b=%0d d=%0d e=%0d",c3.p1.a,c3.p1.b,c3.d,c3.e);  
             $display("a=%0d b=%0d d=%0d e=%0d",c2.p1.a,c2.p1.b,c2.d,c2.e);  
           c3.p1.a=8;  
           c2.p1.b=9;  
           $display("a=%0d b=%0d d=%0d e=%0d",c3.p1.a,c3.p1.b,c3.d,c3.e);  
            $display("a=%0d b=%0d d=%0d e=%0d",c2.p1.a,c2.p1.b,c2.d,c2.e);   
         end   
       endmodule  
  
  
  
  
 ** Output**

          a=1 b=2 d=3 e=4    
          a=1 b=2 d=3 e=4     
          a=1 b=2 d=6 e=4     
          a=1 b=2 d=3 e=7     
          a=8 b=2 d=6 e=4     
          a=1 b=9 d=3 e=7     


### Shallow cpoy 

         class p ;
            int a=1;
           int b=2;
        endclass

         class c;
           int d=3;
           int e=4;
          p p1; 
            
          function new();
            p1 =new();
          endfunction
  
  
  
        endclass

       module tb;
         c c2,c3;
       initial begin
        c2=new();
    
         c3=new c2;
         $display("a=%0d b=%0d d=%0d e=%0d",c3.p1.a,c3.p1.b,c3.d,c3.e);
         $display("a=%0d b=%0d d=%0d e=%0d",c2.p1.a,c2.p1.b,c2.d,c2.e);
         c3.d=6;
         c2.e=7;
         $display("a=%0d b=%0d d=%0d e=%0d",c3.p1.a,c3.p1.b,c3.d,c3.e);
         $display("a=%0d b=%0d d=%0d e=%0d",c2.p1.a,c2.p1.b,c2.d,c2.e);
         c3.p1.a=8;
         c2.p1.b=9;
         $display("a=%0d b=%0d d=%0d e=%0d",c3.p1.a,c3.p1.b,c3.d,c3.e);
         $display("a=%0d b=%0d d=%0d e=%0d",c2.p1.a,c2.p1.b,c2.d,c2.e);
        end
       endmodule
  
  **Output**

       a=1 b=2 d=3 e=4
       a=1 b=2 d=3 e=4
       a=1 b=2 d=6 e=4
       a=1 b=2 d=3 e=7
       a=8 b=9 d=6 e=4
       a=8 b=9 d=3 e=7