![IMG_3150](https://user-images.githubusercontent.com/131681394/235158816-5f7becb7-e606-4779-8447-429cfb31c1d9.jpg)

````
int red = 10;
int yellow = 9;
int green = 8;
int button = 12; // switch is on pin 12
int buzzer = 6; 

void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow,OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(button, INPUT);
  digitalWrite(green, HIGH);
  pinMode(buzzer, OUTPUT);
}

void loop(){
  if (digitalRead(button) == HIGH){
    delay(15); //software debounce
    if (digitalRead(button) == HIGH){
      // if the switch is HIGH, ie. pushed down - change the lights1
      changeLights();
      delay(15000); // wait for 15 seconds
    }
  }
}

void changeLights(){
  noTone(buzzer);
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(3000);

  noTone(buzzer);
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(5000);

  noTone(buzzer);
  digitalWrite(yellow, HIGH);
  delay(2000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  tone(buzzer, 1000);
  delay(1000);
  noTone(buzzer);
  delay(3000);
}
````