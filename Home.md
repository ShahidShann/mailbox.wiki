# Mailbox

A System-Verilog mailbox is a way of communication between different processes to exchange data. One process can put data into a mailbox that stores data internally and can be retrieved by another process. Mailbox behaves as first-in, first-out (FIFO). 

## Types in mailbox
Mailbox is classified into two types.


![typesinmailbox_new](https://user-images.githubusercontent.com/110398433/194801326-57b21360-bd89-40a6-9657-ead2cc8a958f.png)


          Fig-1 Types in mailbox

Based on size, mailbox can take two forms :-    
1.**Bounded**    
2.**Unbounded**

###  Generic Mailbox

The generic mailbox can be put or get data of any data type like int, bit, byte, string, etc. By default, the mailbox is a type-less or generic mailbox.

**Syntax**
```
mailbox <mailbox_name>
```

#### Bounded

If the size of the mailbox is defined then it is a bounded mailbox. When the mailbox is full, no further data can be put in the mailbox until an item or data is get from the mailbox.

**Code snippet**:
```
class A;

   int a;
   int i;
   mailbox m;

   function new(mailbox m1);
      this.m = m1;
   endfunction

   task tra_data();

      for(i =0;i<3;i++)begin:BEGIN_MAIN

         if(m.num()==2)begin:BEGIN_1
         $display("mailbox is full");

      end:BEGIN_1

      else
         begin:BEGIN_2

            a++;
            m.put(a);
            $display("[%0t] 1. Transmitter: value of a = %0d",$time,a);

         end:BEGIN_2

      end:BEGIN_MAIN

   endtask

endclass:A

class B;

   int a;
   int i;
   mailbox m;

   function new(mailbox m2);
      this.m = m2;
   endfunction

      task rec_data();

         begin:BEGIN_MAIN

            m.get(a);
            $display("[%0t] 2. Receiver: value of a = %0d",$time,a);
         end:BEGIN_MAIN
 
   endtask

endclass:B

module tb();

   A a1;
   B b1;
   mailbox mb = new(2);

   initial begin:BEGIN_MAIN

      a1 = new(mb);
      b1 = new(mb);
      repeat(3)

      begin:BEGIN_1
         
         a1.tra_data();
         $display("...............................................");
         b1.rec_data();

      end:BEGIN_1

   end:BEGIN_MAIN

endmodule:tb
```

**Output**:-


**Github lab link**:-
**Github logfile link**:-

#### Unbounded

If the size of the mailbox is not defined then it is a unbounded mailbox.

**Code snippet**:-
```
class A;

  int a;
  int i;
  mailbox m;

  function new(mailbox m1);
    this.m = m1;
  endfunction

  task tra_data();

    for(i =0;i<3;i++)begin:BEGIN_MAIN

      a++;
      m.put(a);
      $display("[%0t] 1. Transmitter: value of a = %0d",$time,a);

    end:BEGIN_MAIN

  endtask

endclass:A

class B;

  int a;
  int i;
  mailbox m;

  function new(mailbox m2);
    this.m = m2;
  endfunction

  task rec_data();

    begin:BEGIN_MAIN

      m.get(a);
      $display("[%0t] 2. Receiver: value of a = %0d",$time,a);

    end:BEGIN_MAIN


  endtask

endclass:B


module tb();

  A a1;
  B b1;
  mailbox main = new();

  initial begin:BEGIN_MAIN
    a1 = new(main);
    b1 = new(main);

    repeat(2)
    begin:BEGIN_1

      a1.tra_data();
      $display("...............................................");
      b1.rec_data();

    end:BEGIN_1

  end:BEGIN_MAIN

endmodule:tb

