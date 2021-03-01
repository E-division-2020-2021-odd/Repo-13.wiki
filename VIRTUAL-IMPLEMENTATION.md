
#  BILL OF MATERIALS
|SL.NO|Materials|specifications|Quantity|
|-----|---------|--------------|--------|
|01| clamp|single |82|
|02|DC motor clamps| |04|
|03|screws/nuts| half inch|172|
|04|foam sheat|1m x 1m x 2mm|1  |
|05|DC motor|15RPM  |04|
|06|servo motor|SG90  |01|
|07|arduino|mega 2056  |01|
|08|relay|1 chanel  |04|
|09|bluetooth|  |01|
|10|robo wheels| 10 - 12 cm |04|
|11|IR sensor|  |01|
|12|IR thermal sensors|  |01|
|13|ultrasonic sensor|  |01|
|14|sanitizer container|700 ml  |01|
|15|LCD display|16*32bits  |01|
|16|motor pump|  |01|
|17|bluetooth speakers|  |01|


## battery and motor sizeing
### motor sizeng
weight of whole system is=6 kg.
ie = mg
daimetre of wheel is 12 cm

load = mgd/2
T=6*12/2
 =36 kg-cmcube
we need 4 motor 
Each motor gets 36/4 kg-cmcube =8kg-cm cube

=>then we need dc motors of 15 rpm at 12 volt
### battery sizeing

as we need 4 dc motors of 12 volt and 300 mAmp each
Total current is = 4x300*10^-3
                 = 1.2 amp

we will consider factor of safety
  => 1.2*1.2=1.44 Amp


=>12 volt and 1.5 Amp (1)


as we are also using 1 servo of 5 volt and 600 mAmp 
and a dc motor pump of 5 volt and 1000 mAmp 
total current required is= 1600x1.2(FOS)
 =1920 mAmp


=> 5 volt and 2 Amp
