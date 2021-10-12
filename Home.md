# VESM1 Insect Robot Verkefni

### Verkefnadagbók
***

05.10.21

Við beygðum stangir til að búa til lapirnar fyrir róbotann, við gerðum 2 hvor. Aron borði holur fyrir mótorinn og lappirnar, festi mótorinn og járnstangir fyrir lapirnar. Gabriel límdi lappirnar við plast hólk og seti þær á róbotinn. Hann prófaði líka mótorinn og rafrásinna með ljósonum.

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/IMG_0733.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/IMG_0734.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/IMG_0735.JPG)

07.10.21

Aron byrjaði að beygja stangir fyrir festingar sem fara frá löpponum við mótorinn. Gabriel festi stangirnar við mótorinn. Síðan vorum við aðalega að laga festingarnar og fleira til að láta róbotinn ganga.

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur%202%2C1.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur%202%2C2.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur%202%2C3.JPG)

12.10.21

Gabriel byrjaði að setja nýjan mótor fyrir hala og tengja hann við arduino tölvuna. Aron lóðaði rafrás fyrir perurnar. Síðan setum við allt saman og próuðum hann. Við þurftum aðeins að laga festingarnar við frá löpponum við mótorinn. Síðan gerði Gabriel skó fyrir lappirnar og Aron kláraði verkefnadagbókinna.
 
Mynidir úr dag 12.10.21 :

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur3%2C1.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur3%2C2.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur3%2C3.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur3%2C4.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur3%2C5.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur3%2C6.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur3%2C7.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur3%2C8.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur3%2C9.JPG)

![](https://github.com/Gabrynio101/Vesm1-Insect-robot/blob/main/Dagur3%2C10.JPG)

Myndband:

https://youtu.be/LdPXA0RhKg0

Kóðinn: 

#include <Servo.h>  // Servo library

Servo myservo;      // Servo fyrir fætur
Servo myservo2;     // Servo nr. 2 fyrir t.d. haus, fálma, hala 
#define GREEN 12    // pinnaport 12 fyrir grænt LED
#define RED 13      // pinnaport 12 fyrir rautt LED

void setup() {
  myservo.attach(5);        // port fyrir Servo mótor nr. 1
  myservo2.attach(6);       // port fyrir servo mótor nr. 2
  pinMode(GREEN, OUTPUT);
  pinMode(RED, OUTPUT);
}

void loop() {
  digitalWrite(GREEN,HIGH);
  digitalWrite(RED,LOW);
  myservo.write(0);          // Turn clockwise at high speed
  myservo2.write(30);
  delay(1000);

  digitalWrite(GREEN,LOW);
  digitalWrite(RED,HIGH);
  myservo.write(180);
  myservo2.write(140);
  delay(1000);
}