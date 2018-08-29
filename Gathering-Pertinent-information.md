# Gathering Pertinent Information
## Introduction
The bots were buid by tech firm  EPFL in lausanne switerzland ,and the research team published its work in a recent of the journal "Nature communication

 Robert Wood, leader of Harvard’s robotic-fly project and a professor at the university’s school of engineering and applied sciences.
After more than seven years of work studying flight dynamics and improving various parts, Wood’s fly finally took off this spring. “When I got the fly to take off, I was literally jumping up and down in the lab,” he says.

Other researchers have built robots that mimic insects, but this is the first two-winged robot built on such a small scale that can take off using the same motions as a real fly. The dynamics of such flight are very complicated and have been studied for years by researchers such as Ron Fearing, Wood’s former PhD advisor at the University of California, Berkeley. Fearing, who is building his own robotic insects, says that he was very impressed with the fact that Wood’s insect can fly: “It is certainly a major breakthrough.” But Fearing says that it is the first of many challenges in building a practical fly.

![spider bug bot](https://farm6.static.flickr.com/5214/5422686531_d03a604389_b.jpg)

                                  [Fig.1:spider bug bot]


## Principle of bug bot

A mobile robot needs locomotion mechanisms to make it enable to move through its environment. There 
are several mechanisms to accomplish this aim; for example one, four, and six legged locomotion and 
many configurations of wheeled locomotion. The focus of this elaboration is legged and wheeled locomotion. 

**six leg robot mechanism:**

Six legged locomotion is the most popular legged locomotion concept because of the ability of static 
stable walking. The most used static stable gait is the tripod gait, where each times the two exterior legs 
on the one side and the inner leg of the other side are moved together. Due to the possibility of static 
stable gaits the control complexity is reduced on the one hand, because there is no issue of stability 
control in general, but on the other hand most six legged robots legs have three degrees of freedom and 
six legs have to be controlled, so leg coordination becomes more complex. Six legged robots are often 
inspired by nature, two examples of such robots are Lauron  and Genghis . 
One approach to reduce the complexity of controlling is to decentralize the control of the robot. Studies of 
the nervous system of six legged animals have shown that most six legged animals control their leg 
movement locally and not by brain . An often used example for six legged robots is the stick insect. 
Lauron III  is an example of a six legged robot which is inspired it. The Lauron project began 
in 1993, Lauron III is the current robot which was developed in 2001and is still advanced by the 
Forschungszentrum Informatik, group IDS in Karlsruhe. Lauron III has a lenth of 0.5 meter, a height of 
0.3 meter, width of 0.8 meter, a weight of 18 kg and each leg has three degrees of freedom. Each leg is 
controlled by one Siemens 80C176 microcontroller, all legs are connected among each other and with an 
onboard PC/104 (equipped with a Pentium II 400 and a Real Time Linux) by a CAN-Bus . 
The control software of Lauron III is built (like the hardware architecture) hierarchically. The software is 
divided into modules for different subtask and is distributed to the microcontrollers and the PC/104. 
These different modules are a joint controller for each joint (gets as input an angle and sets the joint 
accordant to the angle), a leg controller for each leg (routes angles to the joint controllers to set the 
footprint to a defined position) and a gait controller (coordinates the legs). Dividing the complex overall 
control system into smaller subsystems makes developing the overall system easier and more 
understandable. Another advantage is that subsystems can be developed and tested independently without 
changing the whole system.

![6 leg mechanism](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTWWVWGjRvHsmv_RnZ8RDCALzzVx983f3q04Tp1CIsv8uW_x0tV)
 
                                        [fig.2:Six leg mechanism]
 

## Application of bug bot

* Exploring dangerous and / or rough areas for humans. For instance searching for survivors after a nuclear disaster, exploring war zones, inspecting unstable buildings after natural disasters such as an earthquake, tsunami or a volcanic eruption. 
* Equipped with sensors and weapons, such a robot could be used in a crisis or war to avoid risking human lives in battle, 
Defusing bombs such as land mines.
* Currently robots with tracks are used to do this but this robot spider would have the serious advantage in that it could be used in more impassable areas than the current robots. 
* Guarding property.












![bug bot](https://upload.wikimedia.org/wikipedia/commons/6/69/HEX_BUG_DELTA_03.jpg)

                                           [3.Bug bot]

## Components 

* DC motor mounts

* Click and stick base 

* Power switch

* spider's bezel

* wheels

* Arduino nano microcontroller

* microcontroller connections

* LED's

* stabilizer bar

### Components description

### 1. Microcontroller

A microcontroller is a small computer on a single integrated circuit. In modern terminology, it is similar to, but less sophisticated than, a system on a chip or SoC; an SoC may include a microcontroller as one of its components. A microcontroller contains one or more CPUs (processor cores) along with memory and programmable input/output peripherals. Program memory in the form of ferroelectric RAM, NOR flash or OTP ROM is also often included on chip, as well as a small amount of RAM. Microcontrollers are designed for embedded applications, in contrast to the microprocessors used in personal computers or other general purpose applications consisting of various discrete chips.

Microcontrollers are used in automatically controlled products and devices, such as automobile engine control systems, implantable medical devices, remote controls, office machines, appliances, power tools, toys and other embedded systems. By reducing the size and cost compared to a design that uses a separate microprocessor, memory, and input/output devices, microcontrollers make it economical to digitally control even more devices and processes. Mixed signal microcontrollers are common, integrating analog components needed to control non-digital electronic systems.

![Arduino](https://upload.wikimedia.org/wikipedia/commons/0/0f/Clone-Arduino-nano.jpg)

                                           [fig.3:Ardino nano microcontroller]

## Arduino Architecture:
Arduino’s processor basically uses the Harvard architecture where the program code and program data have separate memory. It consists of two memories- Program memory and the data memory.The code is stored in the flash program memory, whereas the data is stored in the data memory. The Atmega328 has 32 KB of flash memory for storing code (of which 0.5 KB is used for the bootloader), 2 KB of SRAM and 1 KB of EEPROM and operates with a clock speed of 16MHz.



2. ### Led
![led](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/LED%2C_5mm%2C_green_%28en%29.svg/432px-LED%2C_5mm%2C_green_%28en%29.svg.png)

                                                   [fig.4:LED]

**Principle**: A light-emitting diode is a two-lead semiconductor light source. It is a p–n junction diode that emits light when activated. When a suitable voltage is applied to the leads, electrons are able to recombine with electron holes within the device, releasing energy in the form of photons.

**Working Principle**: 
A light-emitting diode is a two-lead semiconductor light source. It is a p–n junction diode that emits light when activated. When a suitable voltage is applied to the leads, electrons are able to recombine with electron holes within the device, releasing energy in the form of photons. This effect is called electroluminescence, and the color of the light (corresponding to the energy of the photon) is determined by the energy band gap of the semiconductor.

![led diagram](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d7/PnJunction-LED-E.svg/395px-PnJunction-LED-E.svg.png)

                                            [fig.5:Interior view of LED]


### 3.wheels
Wheel and axle, basic machine component for amplifying force. In its earliest form it was probably used for raising weights or water buckets from wells. I* ts prAn infrared sensor is an electronic instrument that is used to sense certain characteristics of its surroundings. It does this by either emitting or detecting infrared radiation. Infrared sensors are also capable of measuring the heat being emitted by an object and detecting motion.inciple of operation is demonstrated by the large and small gears attached to the same shaft, as shown at A in the illustration.

![wheels](https://us.123rf.com/450wm/arogant/arogant1111/arogant111100069/11519454-antikes-wagenrad-aus-holz-und-eisen-ges%C3%A4umten-gemacht-isoliert-%C3%BCber-wei%C3%9Fem-hintergrund.jpg?ver=6)

                                               [fig.6:Wheels]




### 4.IR sensor

An infrared sensor is an electronic instrument that is used to sense certain characteristics of its surroundings. It does this by either emitting or detecting infrared radiation. Infrared sensors are also capable of measuring the heat being emitted by an object and detecting motion.

**Working:**

An infrared  sensor circuit is one of the basic and popular sensor module in an electronic device. This sensor is analogous to human’s visionary senses, which can be used to detect obstacles and it is one of the common applications in real time.
**IR Sensor Applications:**

IR sensors are used in various Sensor based projects and also in various electronic devices which measures the temperature.
[Ref.no:3]

![ir sensor](https://upload.wikimedia.org/wikipedia/commons/d/da/Infrared_Transceiver_Circuit.jpg)

                                            [fig.7:IR Sensor]
                                                  Ref.no:4

## 5.stabilizer bar
 The stabilizer bars are used to stabilize or support the body of the bug bot.A stabilizer bar tries to keep the bot's body flat by moving force from one side of the body to another.If you don't have a stabilizer bar, you tend to have a lot of trouble with body roll in a turn.

![stabilizer](https://upload.wikimedia.org/wikipedia/commons/a/a9/Alfetta_front_suspension_antiroll.jpg)

                                                [fig.8:Stabilizer]

## 6.DC motor 
A motor is an electrical machine which converts electrical energy into mechanical energy.

![DC motor](https://upload.wikimedia.org/wikipedia/commons/thumb/6/64/Transformer3d_col3.svg/1280px-Transformer3d_col3.svg.png)

                                                     [fig.9:Motor]
                                                        Ref.no:1
https://upload.wikimedia.org/wikipedia/commons/thumb/6/64/Transformer3d_col3.svg/1280px-Transformer3d_col3.svg.png


**The principle of working of a DC motor**:"whenever a current carrying conductor is placed in a magnetic field, it experiences a mechanical force". The direction of this force is given by Fleming's left hand rule and it's magnitude is given by F = BIL. Where, B = magnetic flux density, I = current and L = length of the conductor within the magnetic field.

When the armature of the motor is rotating, the conductors are also cutting the magnetic flux lines  and hence according to the Faraday's law of electromagnetic induction, an emf inducThe circuit diagram below illustrates the direction of the back emf and armature current. Magnitude of Back emf can be given by the emf equation of DC generator.es in the armature conductors. The direction of this induced emf is such that it opposes the armature current (Ia) .

![motor circuit diagram](https://2.bp.blogspot.com/-LQ82_vbXsos/Uwl6nP7xZbI/AAAAAAAAAfA/8T76bjDuzkY/s1600/back-emf.png)
                                       [fig.10:Motor circuit diagram]

### Cost Estimation:

|Component|Cost in rupees|
|---------|--------------|
|LED| 10|
|Arduino nano| 200 |
|Power switch| 40 |
|DC motor| 35 |
|Bezel| 50 |
|Wheels| 150 |
|Connection wires| 200 |
|Others| 500 |
|TOTAL| 1185 |


# DIY projects:
## 1.bug robot:

It is powered by a coin cell and moves very fast randomly like an insect. You can change and experiment with the shape of legs to change the direction of motion.
Materials required:

. Coin cell Holder

. Coin cell battery

. LEDs--------------- x 2

. ON/Off Switch

. Vibrator motor from an old mobile phone

. Two Hard Wires (about 5 cm)

![bug bot.1 pic](https://cdn.instructables.com/FR2/XOUW/INBZ01QW/FR2XOUWINBZ01QW.LARGE.jpg?auto=webp&crop=3:2)

[fig.11:bug bot circuit diagram]


## 2.Animal bot

In 1984, Italian neuroscientist Valentino Braitenberg published a book exploring how complex animal behaviors might arise from simple networks of nerves, sense organs, and muscles. That book, Vehicles, inspired a robotics movement now known as BEAM (Biology, Electronics, Aesthetics, Mechanics), which is dedicated to designing simple robots that do complex things. You can build your own BEAM robot with only four switches, two batteries, and two motors. Despite its simplicity, this basic, buglike robot can detect and avoid obstacles, shut down if lifted or flipped, and wake or sleep on command. 

![DIY 2 ](https://www.popsci.com/sites/popsci.com/files/styles/655_1x_/public/opener_bug-bot.jpg?itok=JVMx3GiF&fc=37,27)

                                                  [fig12:Animal robot]


* https://www.youtube.com/watch?v=jzJrXy5HVHw
How to make Mini Bug Bot | Ant Robot | Very Easy & Super Simple!
BY:Vimal Chintapatla 
 


* https://youtu.be/8u0qE6suEHE
(Video to build a bug bot)


* https://www.instructables.com/id/BaW-Bot-Part-2-Build-the-motor-controller-body/
(BAW-BOT PART 2: BUILD THE MOTOR-CONTROLLER & BODY
By AndyTallack in Technology Robots)


* https://www.youtube.com/watch?v=EBrX3smHtes
(How to make a simple walking insect robot.
By:Burhan Saifullah)


* Design and prototype of a six-leggedwalking insect robotServet Soyguder and Hasan AlliMechanical Engineering Department, Firat University, Elazig, Turke .

Design of six-legged walking insect robotOur design is inspired by the creature rather than an attemptto copy it, since that is not always possible or desirable withcurrent technology. Although the locomotion of animals,including many insects, is superior to current robots, we use adifferent design for our legged robot than that found innature. Our motion mechanism couples the robot joints inorder to reduce the number of actuators and simplify thecontrol. Actuators are generally heavy, so a reduction in theirnumber lowers energy consumption.The recent robots use at least one actuator for each leg(such as RHex) and generally one actuator per joint (Saranliet al., 2001; Lin et al., 2005; Lin et al., 2006; Barfoot et al.,2006). Simple mechanical coupling can ease the design oflegged robots and use fewer actuators. However, this reducesmobility, so only straight-line trajectories are attempted in thisstudy.The legged robot has two degrees of freedom (DOF) ineach of its identical legs. Our aim is for the robot to walk onsmooth ground and to verify a tripod gait pattern similar to cockroach.

(PDF) Design and prototype of a six-legged.... Available from: https://www.researchgate.net/publication/233603604_Design_and_prototype_of_a_six-legged_walking_insect_robot [accessed Aug 28 2018].

(PDF) Design and prototype of a six-legged.... Available from: https://www.researchgate.net/publication/233603604_Design_and_prototype_of_a_six-legged_walking_insect_robot [accessed Aug 28 2018].




The above DIY projects describes about the process to build a spider bug bot .The way it works .It also describes the various parts used to build an spider bug bot. 


* https://www.researchgate.net/publication/279166382_Design_of_Six_Legged_Spider_Robot_and_Evolving_Walking_Algorithms

 Abstract—In this paper, the development of a legged robot which have needed features for search and rescue operations to access to survivors is aimed. Different walking algorithms are designed  for  this  purpose  and  tested  their  performance. Six-legged  walking  robot  is  affected  by  environmental conditions  thus  encountered  conditions  are  minimized. Additionally, the search team which is exposed to the risk of accidents is reduced and more detailed. The investigation about the  possibility  of  problems  such  as  accident,  battery  life  is largely scaled. Control of robot is provided via communications port  on  computer.  The  legged  robot  inspired  by  spider  is developed  with  the  control  mechanism  and  executes  various walking  behavior. The  effectiveness of the robot is  measured according to the performance on rough terrain through six legs. Functional  algorithms  are  built  for  flexible  motion  against different conditions such as rough terrain, pit. In the same time, the algorithms moving at various speeds related to structure of legs are presented. The robot used in  the project is called as TKSPIDER1 which has three servo motors in each leg.  Index  Terms—Spider  robots,  mobile  robots,  Hekxapod, search and rescue.   I.  INTRODUCTION Important developments have been occurred in the history of  science  and  technology. Among them,  the  concept  and applications  of  robots  with  each  passing year  are  a larger place.    Speed and economic advantages in daily life and industrial applications have increased the use of robots day by day.  The  robot  is  an  electromechanical  system  which  is capable  of  autonomous  or  preprogrammed  tasks.  Robots independently  can  also  operate  under  the  control  of  a computer  program  such  as  can  be  directly  operated  by operator. Six-legged robots can be used as search and rescue robots, space robots and  discover robots. In  these fields, hexapod robots present opportunities as having small size and practical mobility.  When  viewed  from  this  perspective,  six-legged walking robot can be easily scroll by produced algorithms in all types of terrain is an advantage. The acceptable number of legs and the ability to move provide more controlled balance to the robot when compared to the majority of multi-legged robots. RHEX robot is the best known in multi legged robots [1].  Manuscript received  September 15, 2014; revised December 9, 2014.  This work was supported in part by the  Selcuk University under project BAP-14701684.  The  authors  are  with  the  Department  of  Electrical  and  Electronics Engineering,  Selcuk  University,  42075,  Konya,  Turkey    (tel.: +90-332-223-3726;  fax:  +90-332-241-0635;  e-mail: tolgakarakurt@gmail.com,  durdu.1@selcuk.edu.tr, nyilmaz@selcuk.edu.tr). RHEX is high performance six legged robot that does not include more complicated mechanism in structure (see Fig. 1). Lauron III was built by FZI (Forschungszentrum Informatik). Each  leg  of  the  robot  has  three  degrees  of  freedom  and provided with a three-axis force sensor. The robot contains 12 actuators which each has a current sensor that can be used to detect forces opposing to its movement as shown in Fig. 2 [2]. Also  Genghis  robot  was  designed  by  MIT(Massachusets Institute of Technology) and each leg of the  Genghis robot has 1 degree of freedom(DOF), the control of system was performed  with  totally  6  motor,  as  shown  in  Fig.  3. TKSPIDER1 is also shown in Fig. 4.   Fig. 1. Rhex [1].   Fig. 2. LauronIII [2].   Fig. 3. Genghis [3].  Mobile  robots  should  be  efficient  about  their  power resources and high performance. Also for this purpose, weight of the materials used in the structure and control elements should be considered. Use the minimum number of actuator and suitable mechanism design may be a few of them. On the Design of Six Legged Spider Robot and Evolving Walking Algorithms Tolga Karakurt, Akif Durdu, and Nihat Yilmaz International Journal of Machine Learning and Computing, V 

(PDF) Design of Six Legged Spider Robot and.... Available from: https://www.researchgate.net/publication/279166382_Design_of_Six_Legged_Spider_Robot_and_Evolving_Walking_Algorithms [accessed Aug 29 2018].


## Refrence


 1. https://upload.wikimedia.org/wikipedia/commons/thumb/6/64/Transformer3d_col3.svg/325px-Transformer3d_col3.svg.png

(Fig.9:DC motor)



2. https://goo.gl/images/YEe1wu

 (Published on Dec 5, 2013
 Adam's cave to check out his latest obsession, a robot spider with incredibly realistic movement. Adam shows off the special box and platform he built to tinker and calibrate the spider, and then sends it crawling around the pool table in his shop. It's not for the arachnophobic!)




3.  https://www.elprocus.com/infrared-ir-sensor-circuit-and-working/

 (Infrared IR Sensor Circuit Diagram and Working Principle
 by Tarun Agarwal )



4.  https://upload.wikimedia.org/wikipedia/commons/d/da/Infrared_Transceiver_Circuit.jpg

(fig.7:IR Transceiver)


6.  https://upload.wikimedia.org/wikipedia/commons/thumb/d/d7/PnJunction-LED-E.svg/395px-PnJunction-LED-E.svg.png

(fig.5:Interior view of LED)



7.  https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/LED%2C_5mm%2C_green_%28en%29.svg/432px-LED%2C_5mm%2C_green_%28en%29.svg.png

 (fig.4:LED)



8.  https://upload.wikimedia.org/wikipedia/commons/0/0f/Clone-Arduino-nano.jpg

(fig.3:Ardino nano microcontroller)



9. https://farm6.static.flickr.com/5214/5422686531_d03a604389_b.jpg 

(fig.1:Spider bug bot)



10.  https://en.wikipedia.org/wiki/Microcontroller

(Microcontroller definition :From Wikipedia, the free encyclopedia)

11.  https://upload.wikimedia.org/wikipedia/commons/a/a9/Alfetta_front_suspension_antiroll.jpg

 (fig.8:Stabilizer bar)



12.  https://upload.wikimedia.org/wikipedia/commons/thumb/6/64/Transformer3d_col3.svg/1280px-Transformer3d_col3.svg.png

(fig.9:DC motor)



13. https://2.bp.blogspot.com/-LQ82_vbXsos/Uwl6nP7xZbI/AAAAAAAAAfA/8T76bjDuzkY/s1600/back-emf.png

(fig.10:Motor circuit diagram)



14.  https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html 

 (How A DC Motor Works?
 By Kiran Daware )



15.  http://www2.cs.siu.edu/~hexmoor/classes/CS404-S09/RobotLocomotion.pdf

(Principles of robot locomotion 
  Bt:Sven Böttcher )




16.  https://www.instructables.com/id/How-to-Make-a-Tiny-Bug-Robot-at-Home/

(DIY project 1)
 HOW TO MAKE A TINY BUG ROBOT AT HOME
 By Techgenie in Technology Electronics



17.  https://www.popsci.com/sites/popsci.com/files/styles/655_1x_/public/opener_bug-bot.jpg?itok=JVMx3GiF&fc=37,27

 (fig.12:Animal robot)
 (DIY project 2)



18.  https://www.popsci.com/build-an-obstacle-dodging-bug-bot

(Build An Obstacle-Dodging Bug Bot
A simple but smart robot
 By Sean Michael Ragan  May 20, 2016)


19.  https://www.goodreads.com/book/show/122299.Robot_Building_for_Beginners
 (Robot Building for Beginners
 by David Cook)


* ![bug bot with attached battery](http://nxtprograms.com/spider/DCP_7536.JPG)
