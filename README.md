# 1.RANDOMIZATION-AND-CONSTRAINTS-USING-SYSTEMVERILOG-PG_UVM_LAB
## EXPERIMENT – 1 RANDOMIZATION AND CONSTRAINTS USING SYSTEMVERILOG
## AIM
To study and implement constrained randomization using SystemVerilog classes and verify the generated randomized values using Synopsys VCS.
## SOFTWARE REQUIRED
•	Synopsys VCS 
•	Verdi (Optional for waveform viewing) 
•	Linux/Ubuntu Environment 
## THEORY
Randomization is an important feature in SystemVerilog verification environments. It helps generate different input combinations automatically for better functional verification coverage.
System Verilog provides:
•	rand keyword for random variables 
•	constraint blocks to limit randomized values 
•	randomize() method to generate random data satisfying constraints 
Constrained randomization improves:
•	Verification efficiency 
•	Functional coverage 
•	Detection of corner-case bugs 
## PROGRAM
Design and Testbench Code (exp1.sv)
```
class transaction;
  // Random variables
  rand bit [3:0] a;
  rand bit [3:0] b;
  // Constraint block
  constraint value_c {
    a inside {[1:10]};
    b inside {[5:15]};
  }
  // Display function
  function void display();
    $display("Randomized Values : a = %0d , b = %0d", a, b);
  endfunction
endclass
module test;

  transaction tr;

  initial begin

    tr = new();

    repeat(10) begin
      if(tr.randomize())
        tr.display();
      else
        $display("Randomization Failed");
    end
    $finish;
  end
endmodule
```
## PROCEDURE
1.	Open Linux terminal. 
2.	Create the source file: 
gedit exp1.sv
3.	Copy and save the SystemVerilog code. 
4.	Compile using Synopsys VCS: 
vcs -sverilog exp1.sv -o simv
5.	Run the simulation: 
./simv
6.	Observe randomized outputs. 
## EXPECTED OUTPUT
Randomized Values : a = 4 , b = 8
Randomized Values : a = 7 , b = 12
Randomized Values : a = 2 , b = 6
Randomized Values : a = 10 , b = 15
...
Values generated will change for every simulation because of randomization.
## RESULT
Thus, constrained randomization using SystemVerilog was implemented successfully and verified using Synopsys VCS simulation tool.
## VIVA QUESTIONS
1.	What is randomization in SystemVerilog? 
2.	What is the purpose of constraints? 
3.	Difference between rand and randc? 
4.	What is the use of randomize()? 
5.	Why is constrained random verification important? 
6.	What happens if constraints conflict? 
7.	What is functional coverage? 
8.	Which simulator is used in this experiment? 
## CONCLUSION
The experiment demonstrated the implementation of constrained randomization in System Verilog using classes and constraints. The randomized values were successfully generated and simulated in Synopsys VCS.

