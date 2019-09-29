**TASK 2.1**

**PROBLEM DEFINITION VERSION 1.3**

Design a semi-automated machine which has the features of safety, firm wrapping, easy to use, and must be portable. The size of the machine is 90 * 30 * 30 cm. The cuboidal bars of chocolate should be wrapped by aluminium foil. The chocolate should be of the size 3 * 1 * 1 cm and the material to be wrapped must be of size 7 * 5 cm. The efficiency of the machine must be 2 chocolates/minute and the cost should not exceed Rs. 4000. The machine should display light once it gets started, followed by sensing the presence of chocolate and draw the wrapping foil on the chocolate. It should cut the wrapping foil with given respective sizes and rolled over a conveyor belt through double twisting and delivered to the container bin after the completion of the process. Once the whole process is done with, it alerts the user of the completed process. Within this span, if there is any shortage of the wrapping material, the machine must give a light signal else the different light must be displayed.

**TASK 2.2**


***

|TYPE OF INFORMATION|INPUTS|OUTPUTS|
|---|---|---|
|ENERGY|Electrical energy|Light, Sound energy|
|MATERIAL|Chocolate, Wrapping material|Wrapped chocolate|


**BLACK BOX MODEL:**

![](https://github.com/a-division-2019-20-odd/Repo-09/blob/master/BLACK%20BOX2.png)


**TASK 2.3:**

Main functions of the machine:

1. Input unit.
1. Processing unit.
1. Dispensing unit.

1) **INPUT UNIT:**


***
|USER INPUT|MACHINE OUTPUT|
|---|---|
|1) Supply power| |
| |2)Get started| 
| |3) Display light|
|4) Add the chocolate||
| |5) Sense the chocolate|
| |6) Accept Chocolate|
| |7) Read the chocolate|


2) **PROCESSING UNIT:**


***
|USER INPUT|MACHINE OUTPUT|
|---|---|
| |8) Roll the chocolate|
| |9) Cut the wrap|
| |10) Twist the wrap|
| |11) Alert the user|


3) **DISPENSING UNIT:**


***
|USER INPUT|MACHINE OUTPUT|
|---|---|
| |12) Carry the chocolate|
| |13) Transfer/Deliver the chocolate to the bin|
| |14) Read the process|
| |15) Alert the user|
|16) Collect the wrapped chocolate| |
|17) Turn off| |
| |18) Accept the input|
| |19) Read the input|
| |20) Turn off|


**TASK 2.3.1:**

**FUNCTION TREE:**
![](https://github.com/a-division-2019-20-odd/Repo-09/blob/master/FUNCTION%20TREE2.png)

**TASK 2.3.2:**

**GLASS BOX:**
![](https://github.com/a-division-2019-20-odd/Repo-09/blob/master/Glass%20box4.png)

**TASK 2.3.3:**

**MORPHOLOGICAL CHART:**
![](https://github.com/a-division-2019-20-odd/Repo-09/blob/master/Functions1.png)
**DESIGN 1**

Chocolate enters through Funnel input, the machine senses the chocolate with Touch sensor, uses gravitational force to move ahead and gets sealed through both side and edge sealers and finnaly gives vibration after the completion of the process and displays green light. 
![](https://github.com/a-division-2019-20-odd/Repo-09/blob/master/Design%201.jpg)

**DESIGN 2**

 Chocolate enters through Rectangular input, the machine senses the chocolate with IR sensor, the chocolate moves on a Conveyor belt, gets twisted on either ends by the dc motor and finally gives a buzzer sound after the completion of the process and displays red light.
![](https://github.com/a-division-2019-20-odd/Repo-09/blob/master/Design%202.jpg)

**DESIGN 3**

Chocolate enters through Cylindrical input, the machine senses the chocolate with color sensor, the chocolate travels through the sliding ramp, gets twisted on either ends by the dc motor and finally gives a beep sound after the completion of the process and displays blue light.
![](https://github.com/a-division-2019-20-odd/Repo-09/blob/master/Design%203.jpg)

**DESIGN 4**

Chocolate enters through open space, the machine senses through light sensor, the chocolate is pushed with spring loaded plank and gets sealed with heat sealers and cut them, finally gives the message via bluetooth and displays yellow light.
![](https://github.com/a-division-2019-20-odd/Repo-09/blob/master/Design%204.jpg)

THANK YOU
