The Crowtail- Linear Potentiometer module uses a linear variable resistor with a maximum resistance of 10KΩ. When you move the slider from one side to the other, its output voltage will range from 0v to the Vcc you applied. The panel mount design makes this module easy to be installed in projects.

![](https://www.elecrow.com/wiki/images/thumb/2/20/Crowtail-_Linear_Potentiometer.JPG/400px-Crowtail-_Linear_Potentiometer.JPG)

Features:

30 mm long side length;

Linear resistance taper;

Connection Mode: A(Analog)

Specification:

Item	Min	Typical	Max	Unit

Voltage	3.5	5.0	30	V

Current	-	-	30	mA

Dimension	20 x 60	mm

Net Weight	8.3	g

Rotational life	>15000	cycles

Total resistance	10	KΩ

Stroke length	30	mm

Total resistance tolerance	+/- 20%	/

Usage:

With Arduino

Follow these simple steps to make the Linear potentiometer function as a voltage divider:

1.When using the module in conjunction with an Arduino or a Crowduino, use the Croeduino - Base Shield and connect the Crowtail - Linear Potentiometer module to the shield using a designated Crowtail Interface (e.g., Analog Port 0 as shown below):

![](https://www.elecrow.com/wiki/images/thumb/6/6f/Linear_Pottentiomerter.jpg/400px-Linear_Pottentiomerter.jpg)

2.Connect the board to PC using USB cable.

3.Upload the following sample sketch:

int sensorpin=A0;
int sensorValue=0;
void setup() 
{
   Serial.begin(9600);
}
void loop()
{
  sensorValue = analogRead(sensorpin);
  Serial.print("sensorValue ");
  Serial.println(sensorValue);
}

4. Open the serial monitor. You should see some data from ADC.

![](https://www.elecrow.com/wiki/images/thumb/3/3c/Result.png/400px-Result.png)
