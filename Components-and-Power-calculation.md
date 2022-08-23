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
|1.Drill bit 1(8mm):|
|weight of 8mm drill bit = 0.030kg|
|weight of 1 drill bits of 8mm = 0.030kg*1 = 0.030kg|
|(we used 1 drill bits of size 8mm in single row)|
|Vertical force = W = m*g = 0.030N|


|2.Drill bit 1(5mm)|
|------------------|
|weight of 5mm drill bit = 0.0085kg|
|weight of 1 drill bits of 5mm = 0.0085*1= 0.0085kg|
|(we used 1 drill bits of size 5mm in single row)|
|Vertical force = W =m*g = 0.0085N|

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