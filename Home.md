Welcome to the RescueMaze wiki!
# Serial Commands
### Commands for serial communication between STM and RaspberryPi
* **check** [front dist.] [right dist.] [left dist.] [left temp.] [right temp.] [color] [incl.]
* **getdir** -> [direction to be taken] (0/1/2/3 = FRONT/RIGHT/LEFT/BACK)
* **getinfo** -> [is black] (0/1) [has victim] (0/1)
* **move** [back/forth]
* **end** -> [finished anb returned to start] (0/1)
>following commands will print messages on the standard output and on a log file with different colors
* **debug** [message] 
* **warning** [message]
* **information** [message]