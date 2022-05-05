# 7-Segment Display Counter

**System Diagram:**  
![image](https://user-images.githubusercontent.com/104698523/167042660-ed8848dc-d8a7-494e-b0a8-cf60d29a9798.png)  
**Description:**  
Increments the value (i.e., 0 thru hexadecimal F, then back to 0, etc.) shown on the right-most 7-segment display each time the user releases the top left push-button from a depressed state.  

**Requirements:**  
1. The system shall display a hexadecimal value stored in a counter, from 0 through F.  
1. The system shall initialize the counter value at 0.  
1. The system shall increment the counter by 1 each time a use releases a push-button, after depressing the push-button.  
1. The system shall increment the counter back to 0, after F (i.e., roll over from F to 0).

**Synchronous Logic:**  
Yes, on clock rising edge  

**Inputs:**  
Physical pushbutton “SW1” (i.e., the top-left pushbutton)  
System 25 MHz clock  

**Generics:**  
n/a  

**Outputs:**  
7-segment display “Segment 2” (i.e., the right-most display)  
Port Map: n/a  
Generic Map:  n/a  
Libraries / Used:  ieee / ieee.std_logic_1164.all  

**Resource Utilization:**  
8 IOs  
1 global buffer  
46 LUTs  
34 flip-flops    
