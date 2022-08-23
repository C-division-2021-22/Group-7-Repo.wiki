|Sl.No|Components|No.of components|Specifications|
|-----|----------|----------------|--------------|
|01|Arduino mega|1|100mA|
|02|Touch sensors|4|20mA|
|03|Servo motor|3|300mA|
|08|Adapter|1|15mA|
|11|Buzzer|1|20mA|


**Calculations**
 |For Servo motor|
 |---------------|
|1.Drill bit 1(11.5mm):|
|weight of 11.5mm drill bit = 0.082kg|
|weight of 2 drill bits of 11.5mm = 0.082kg*2 = 0.164kg|
|(we used 2 drill bits of size 11.5mm in single row)|
|Vertical force = W = m*g = 0.164N|

|2.Drill bit 2(6mm)|
|------------------|
|weight of 6mm drill bit = 0.0149kg|
|weight of 3 drill bits of 6mm = 0.0149*3 = 0.0447kg|
|(we used 3 drill bits of size 6mm in single row)|
|Vertical force = W =m*g = 0.0447N|

|3.Drill bit 3(2mm)|
|------------------|
|weight of 2mm drill bit=0.05kg|
|weight of 4 drill bits of 2mm =0.05*4 =0.2kg|
|(we used 4 drill bits of size 2mm in single row)|
|Vertical force= W =m*g = 0.2N|

|Current Calculation|
|-------------------|
|Servo motor:165*3=1950A|
|Arduino mega:100*1=100A|
|Touch sensor:20*3=60A|
|Buzzer:20*1=20A|
|Total current:785*1.2=2556A|