**IDENTIFIED OBJECTIVES:**

1. SAFETY
1. FIRMNESS
1. PORTABLE
1. EASY TO USE

**WEIGHTS ASSIGNED TO THE OBJECTIVES:**


***


|OBJECTIVES|WEIGHTS|
|---|---|
|SAFETY|9|
|FIRMNESS|6|
|PORTABLE|2|
|EASY TO USE|4|

**PUGH CHART:**


***

|OBJECTIVES|DESIGN IDEA 1|DESIGN IDEA 2|DESIGN IDEA 3|DESIGN IDEA 4|
|---|---|---|---|---|
|SAFETY|+|++|DATUM|-|
|FIRMNESS|-|0|DATUM|+|
|PORTABLE|-|+|DATUM|--|
|EASY TO USE|+|+|DATUM|-|
|+ SCORE|13|24|0|6|
|- SCORE|8|0|0|17|
|TOTAL|5|24|0|-11|

Best concept selected is **Design Idea 2**.
![](https://github.com/a-division-2019-20-odd/Repo-09/blob/master/IMG-20191015-WA0010.jpeg)

**JUSTIFICATION**
***
|DESIGN NO.|OBJECTIVE|SCORE GIVEN|JUSTIFICATION|
|---|---|---|---|
|1|SAFETY|9|It is safe as there is no usage of sharp blade.|
| |FIRMNESS|-6|It wraps with more firm as wrapping material is in proper contact.|
| |PORTABLE|-2|It is large in size as compared to design 3.|
| |EASY TO USE|4|The machine is easy to use as it does not require more components.|
|2|SAFETY|18|It is the safest as there is heat required and any sharp things(except blade).|
| |FIRMNESS|0|No difference as both uses same mechanisms.|
| |PORTABLE|2|It is small in dimensions compared to design 3.|
| |EASY TO USE|4|Its is easy to use as there is no complex mechanism involved.|
|3| | |DATUM|
|4|SAFETY|-9|Because some change is temperature may damage the product.|
| |FIRMNESS|6|The firmness of sealing of machine is good as proper sealing takes place.|
| |PORTABLE|-4|The machine is not portable as it is large in size.|
| |EASY TO USE|-4|The machine is not easy to use as damage may happen due to spring loaded plank.|

***
**CLUSTERING OF SUB-FUNCTION AND FUNCTIONS INTO SUB-SYSTEM IN GLASS BOX/FUNCTION TREE**
![](https://github.com/a-division-2019-20-odd/Repo-09/blob/master/chart2.png)

**IDENTIFIED LIST OF SUBSYSTEMS**
***

|Sl.No|SUBSYSTEM NAME|
|---|---|
|1|INPUT UNIT.|
|2|PROCESSING UNIT.|
|3|DISPENSING UNIT.|

***
**COMPONENT HIERARCHY:**


***



 



|INPUT UNIT|PROCESSING UNIT|DISPENSING UNIT|
|---|---|---|
|Rectangular Box|IR Sensor|Conveyor Belt|
|Blade|DC Motor|Collecting Bin|
|Switches|LED Lights|Buzzer|
|Aluminium Foil || |

***

**SYSTEM INTERACTION TABLE:**

**SUB SYSTEM 1:**


***

|INTERACTIONS|SUB SYSTEM 2|SUB SYSTEM 3|
|---|---|---|
|MATERIAL|YES|YES|
|DATA|NO|YES|
|ENERGY|YES|YES|
|SPATIAL|NO|NO|

JUSTIFICATIONS:

* Material interaction takes place as the chocolate is transferred from 1st subsystem to 2nd and 3rd subsystem.
* The LED signal, Buzzer sound is the data interaction sent to 3rd subsystem to alert the user but no interaction with 2nd subsystem.
* The electrical energy is sent to both 2nd and 3rd subsystem as they require electricity to work.
* No spatial interaction with any subsystem.

**SUB SYSTEM 2:**

***

 
|INTERACTIONS|SUB SYSTEM 1|SUB SYSTEM 3|
|---|---|---|
|MATERIAL|YES|YES|
|DATA|NO|NO|
|ENERGY|YES|YES|
|SPATIAL|NO|NO|

JUSTIFICATIONS:

* Material interaction takes place as the chocolate from subsystem 2 is interacted with 1st and 3rd subsystem.
* No data interaction with the subsystems.
* Linear, rotatory motion is transferred to conveyor belts by the dc motors.
* No spatial interactions with any subsystems.

**SUB SYSTEM 3:**


***


|INTERACTIONS|SUB SYSTEM 1|SUB SYSTEM 2|
|---|---|---|
|MATERIAL|YES|YES|
|DATA|YES|NO|
|ENERGY|YES|YES|
|SPATIAL|NO|NO|

JUSTIFICATIONS:

* Material interactions takes place as chocolate is transferred through all the sub systems.
* Light, alerting the user is the data interaction with subsystem 1 and no interaction with subsystem 2.
* Electrical, rotatory energy is interacted with 1st and 2nd subsystem with 3rd subsystem.
* No spatial interactions with any subsystems.
