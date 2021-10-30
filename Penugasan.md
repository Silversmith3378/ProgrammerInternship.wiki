# Penugasan 1

https://www.tinkercad.com/things/lFXZ8V9AJ6q

```
/* code by Arfa Imtiyaz Surapati 
NIM: 21/480658/TK/53036 */
const int mpin1 = 5;	//declaring 1st pin of the L293D (cw rotation)
const int mpin2 = 6;	//declaring 2nd pin of the L293D (ccw rotation)
int speed = 0;			//setting up speed integer for speed adjusting purposes

void setup()			//code inside here will run once
{
  pinMode(mpin1, OUTPUT);//set 1st pin as output
  pinMode(mpin2, OUTPUT);//set 2nd pin as output
  Serial.begin(9600);	 //start Serial function for speed input
  Serial.setTimeout(50); //set the serial timeout to 50ms for faster parseInt reading
}

void loop()				 //code inside here will run indefinitely
{
  if(Serial.available()) {//checking if there's any input from the user
    speed=Serial.parseInt();//put the inputted value into the integer speed
    if(speed>=0) {			//check if the inputted speed is greater than or equal to 0
      digitalWrite(mpin2, LOW);//set the 2nd pin to low to clear any previous usage
      analogWrite(mpin1,speed);//set the 1st pin to the speed value (determined by the input earlier)
    }
    else {					//check if the value is less than 0
      digitalWrite(mpin1, LOW);//set the 1st pin to low to clear any previous usage
      analogWrite(mpin2,-speed);//set the 2nd pin to the speed value (determined by the input earlier)
    }
  }
}
```

# Penugasan 2

https://www.tinkercad.com/things/e4OpVSr6mvE

```
/*Arfa Imtiyaz Surapati
NIM: 21/480658/TK/53036 */

#include <Servo.h>					//include servo library for servo controlling
Servo servo;						//setting up the servo
const int trigPin = 5;				//declaring trig pin of the ultrasonic sensor
const int echoPin = 6;				//declaring echo pin of the ultrasonic sensor
long dist;							//distance variable for saving the distance value
long duration;						//duration variable for calculating the distance
int rot = 0;						//rotation variable for saving the servo rotation value
 
void setup() {						//the code here will run once
  servo.attach(7);					//set the servo pin to 7
  pinMode(trigPin, OUTPUT);			//set the trig pin mode to output
  pinMode(echoPin, INPUT);			//set the echo pin mode to input
}
 
void loop() {						//the code here will run indefinitely
  checkDist();						//calling the checkDist function for checking the distance
  rot = map(dist, 30, 310, 45, 135);//converting the distance value to rotation value
  servo.write(rot);					//rotating the servo to the converted value
}
 
void checkDist(){					//a function for distance checking/calculating
  digitalWrite(trigPin, LOW);		//setting the trig pin to low
  delayMicroseconds(2);				//2 microseconds delay
  digitalWrite(trigPin, HIGH);		//setting the trig pin to high
  delayMicroseconds(10);			//10 microseconds delay
  digitalWrite(trigPin, LOW);		//setting the trig pin back to low
  duration = pulseIn(echoPin, HIGH);//waiting for the sound to bounce back and got detected by the echo pin
  dist = duration*0.034/2;			//inserting the delay time to sound speed to distance conversion formula
}
```

# Penugasan 3

https://www.tinkercad.com/things/cpTuSv2GfKi

```
/*code by Arfa Imtiyaz S
  NIM: 21/480658/TK/53036*/

bool led = false;  //boolean for blinking led
bool on = true;   //boolean for enabling/disabling blink
const int ledpin = 13;  //declaring led's pin
const int btnpin = 2;   //declaring button's pin

void setup()  //code inside here will run once
{
  pinMode(ledpin, OUTPUT);  //setting the led pin mode to output
  pinMode(btnpin, INPUT_PULLUP);  //setting the button pin mode to input, and using internal pull up resistor

  // initialize Timer1
  noInterrupts(); // disable all interrupts
  TCCR1A = 0;
  TCCR1B = 0;
  TCNT1 = 0;

  OCR1A = 31250; // compare match register (16MHz/256)/2Hz
  TCCR1B |= (1 << WGM12); // CTC mode
  TCCR1B |= (1 << CS12); // use 256 prescaler
  TIMSK1 |= (1 << OCIE1A); // enable timer compare interrupt
  interrupts(); // enable all interrupts

  attachInterrupt(digitalPinToInterrupt(btnpin), disableLed, FALLING);  //call the function disableLed when the button is pressed
}

void loop()
{

}

void disableLed() { //this function will be called on button press interrupt
  on = false; //disable the blinking led
  digitalWrite(ledpin, LOW); //turning the led off
}

ISR (TIMER1_COMPA_vect) {
  if (on) { //check if blinking is enabled
    led = !led; //toggle led boolean
    digitalWrite(ledpin, led); //set led on/off depending on boolean
  }
}
```