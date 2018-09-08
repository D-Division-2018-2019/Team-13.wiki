# PROBLEM DEFINATION:

 Design spider bug bot such that cost exceed Rs 4000 which is operated by wireless means.It should be the size of
 15 cubic centimeters by volume,which senses the obstacles at the distance of 5 centimeters.It can move to and fro as well
 left and right,bug bots's eyes can glow.It can used in the insect museum through which we can show basic parts and
 features of various insects,that should be the entertainment to the audience and shuld be asthetically pleasing.


***

## Black box diagram:
![blackbox](https://user-images.githubusercontent.com/42497380/45226105-acb62400-b2db-11e8-84e1-83f3fcedac9b.png)

***

## List of functions:

|Functions|User|Machine|
|---------|----|-------|
|Motion|Give command|Accept command |
|             |Recognise command| 
|             |Start moving accordingly|
|    |     |  |
| | | |
|sensing obstacle|   |Sense the obstacle|
|  | | Stop the robot|
| | |Detect user commands|
| | |Give indication|
| |Detect the indication| |
| |Give command| move accordingly|



***






## Function blocks:
_**1. Motion of the Robot**_

![fun1](https://user-images.githubusercontent.com/42497380/45232465-24407f00-b2ed-11e8-8d82-481b8528d98a.png)


_**2. Power supply**_
![battery](https://user-images.githubusercontent.com/42497380/45232589-87321600-b2ed-11e8-878f-d5d9ed194fb3.png)



_**3. Sensing obstacle**_
![obstacle](https://user-images.githubusercontent.com/42497380/45232611-9c0ea980-b2ed-11e8-8013-260c2cf195b0.png)


***


## Glass box representation:
![glassbox](https://user-images.githubusercontent.com/42497380/45234006-1b9e7780-b2f2-11e8-809b-bc78365dfba1.png)




***


##  MORPHOLOGICAL CHART
|FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|---------|------|------|------|------|
| | | | |
| | | | |
|||||
|ACCEPTING COMMAND|Wi-Fi|Bluetooth|AUX cable| -   |
| |![wifi](https://user-images.githubusercontent.com/42497380/45240938-1f3cf900-b308-11e8-9cad-f20ba15884d8.jpg)|![bluetooth](https://user-images.githubusercontent.com/42497380/45240880-d6854000-b307-11e8-9346-4ae15bdb7d4b.jpg)|![auxcabel](https://user-images.githubusercontent.com/42497380/45240876-ccfbd800-b307-11e8-9eb3-4b01e9c8f6fa.jpg)|
| | | | |
| | | |
| | |	
|INDICATION|IR- Indication|Sound|LED lights|
| |![irindi](https://user-images.githubusercontent.com/42497380/45240892-e13fd500-b307-11e8-9bb7-cdff2a04709f.jpg)|![soundeng](https://user-images.githubusercontent.com/42497380/45242407-8315f080-b30d-11e8-8364-20fd4982e823.png)|![led-lights-4](https://user-images.githubusercontent.com/42497380/45240898-e69d1f80-b307-11e8-99e2-26f90ebb10dd.jpg)|
| | | | |
| |
||
|MOTION|Klann's mechanism|pantograph leg|Two-link manipulator leg| wheels|
| |![klxcp](https://user-images.githubusercontent.com/42497380/45239740-e69b2080-b303-11e8-8bf3-e0b7838b26c5.jpg)|![panto](https://user-images.githubusercontent.com/42497380/45242734-c3c23980-b30e-11e8-94bc-2ceebeabb872.jpg)|![nnnnn](https://user-images.githubusercontent.com/42497380/45242723-b5741d80-b30e-11e8-8c89-44ea3b982c0b.jpg)|
| | | | 
| | | |
| | | |
|SENSOR|I-R sensor|Ultrsonic sensor| -  |  -  |  
|  |![i r sr](https://user-images.githubusercontent.com/42497380/45240884-dc7b2100-b307-11e8-904f-293623c8f897.jpg)|![ultrasonic_sensor](https://user-images.githubusercontent.com/42497380/45243015-ee60c200-b30f-11e8-826d-4512fa006e33.jpg)|


















### Concepts: 

![img-20180907-wa0012](https://user-images.githubusercontent.com/42497380/45236336-31636b00-b2f9-11e8-8413-d8609fda42c9.jpg)
                    
**[Figure:spider bot with Pantograph mechanism]**

***



![img-20180907-wa0006 2](https://user-images.githubusercontent.com/42497380/45236830-9ff4f880-b2fa-11e8-9a43-5151c0ac0bf5.jpg)

**[Figure:Spider bot with Two-link manipulator mechanism]**


***



![img-20180907-wa0009 2](https://user-images.githubusercontent.com/42497380/45236988-1abe1380-b2fb-11e8-9f7e-7f5c79bb805b.jpg)
                 
**[Figure:Spider bot with Klann's mechanism ]**

***


![img-20180907-wa0007 2](https://user-images.githubusercontent.com/42497380/45236950-02e68f80-b2fb-11e8-9e6f-018f7766aa57.jpg)


**[Figure:Spider bot with Klann's mechanism with wheels]**




***
           
## Use case diagram:
![usecase](https://user-images.githubusercontent.com/42497380/45226289-159d9c00-b2dc-11e8-8895-ef234a559537.png)

