Driver swap in AC requires that the start line is positioned before the pits (ideally, after works to). If not, laps will not be counted during driver swap because the driver who leave the server do not cross the line.

Some tracks are already compatible like LeMans 2017, but most of them are not.

The purpose of this tutorial is to create a new layout for an existing track to move the start line.
Some track modding basis are required

Software needed : [3DSimED3](http://sim-garage.co.uk/)

## 1 - Creation of the kn5 file

- Import the kn5 of the track wich contains the start line in 3DsimED3

The start line objects we want to move are AC_TIME_0_L and AC_TIME_0_R

- To find them, go Home > Object By Name and double click on the desired object

![](https://imgshare.io/images/2020/02/23/1.jpg)

We want to move the line before the first pit position : 

- Right click on the posistion you want to move the object > Memorize YXZ

![](https://imgshare.io/images/2020/02/23/2.jpg)

- With object selected, click in the right menu on the MR button, it will move the object on the previously saved position

![](https://imgshare.io/images/2020/02/23/3.jpg)

- Do the same with the other AC_TIME_0_ object

- Click on Home > New to create a new file

- Select AC_TIME_0_L and click on Copy instance

![](https://imgshare.io/images/2020/02/23/4.jpg)

- In the new file go Edit > Paste > Paste Objects

![](https://imgshare.io/images/2020/02/23/5.jpg)

