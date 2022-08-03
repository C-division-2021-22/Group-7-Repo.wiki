|Sl.No|Components|No.of components|Specifications|
|-----|----------|----------------|--------------|
|01|Arduino mega|1|100mA|
|02|Touch sensors|4|4-20mA|
|03|Servo motor|3|300mA|
|04|Green LED's|4|80mA|
|05|Red LED's|5|100mA|
|06|Blue LED's|1|30mA|
|07|Vibration motor|1|75mA|
|08|Adapter|1|15mA|
|09|Printed circuit board(PCB)|1| |
|10|Acrylic sheet| | |
|11|Buzzer|1|20mA|


**Calculations**
 |For Servo motor|
 |---------------|
|1.Drill bit 1(11.5mm):|
|weight of 11.5mm drill bit = 0.082kg|
|weight of 2 drill bits of 11.5mm = 0.082kg*2 = 0.164kg|
|(we used 2 drill bits of size 11.5mm in single row)|
|Vertical force = W = m*g = 0.164N|
|Torque = F*r=0.164g*5.75 = 0.943Nmm|
|New torque = 1.5*0.943 = 1.4145Nmm|
|RPM = 150|

|2.Drill bit 2(6mm)|
|weight of 6mm drill bit = 0.0149kg|
|weight of 3 drill bits of 6mm = 0.0149*3 = 0.0447kg|
|(we used 3 drill bits of size 6mm in single row)|
|Vertical force = W =m*g = 0.0447N|
|Torque = F*r = 0.0447*3 = 0.1341Nmm|
|New torque = 1.5 * 0.1341 = 0.20115Nmm|
|RPM = 1000|

|3.Drill bit 3(2mm)|
|weight of 2mm drill bit=0.05kg|
|weight of 4 drill bits of 2mm =0.05*4 =0.2kg|
|(we used 4 drill bits of size 2mm in single row)|
|Vertical force= W =m*g = 0.2N|
|Torque = F*r =0.2*1 =0.2Nmm|
|New Torque = 1.5*0.2 =0.3Nmm|
|RPM = 1000|


|Current Calculation|
|-------------------|
|Servo motor:100*3=300A|
|Arduino mega:100*1=100A|
|LED's:80+100+30=210|
|Touch sensor:20*4=80|
|Buzzer:20*1=20|
|Vibration motor:75*1=75|
|Total current:785*1.2=942|