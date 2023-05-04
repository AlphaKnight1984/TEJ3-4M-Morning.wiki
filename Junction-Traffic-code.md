![IMG_3238](https://user-images.githubusercontent.com/131681394/236233548-e3da04c8-6864-4e88-8cd1-21fb4ce9dcd1.jpg)
````
int red1 = 10;
int yellow1 = 9;
int green1 = 8;

int red2 = 2;
int yellow2 = 3;
int green2 = 4;

int button = 12; // switch is on pin 12
int buzzer = 6; 

void setup(){
  //light one
  pinMode(red1, OUTPUT);
  pinMode(yellow1,OUTPUT);
  pinMode(green1, OUTPUT);

  //light two
  pinMode(red2, OUTPUT);
  pinMode(yellow2, OUTPUT);
  pinMode(green2, OUTPUT);

  pinMode(button, INPUT);
  digitalWrite(green1, HIGH);
  digitalWrite(red2, HIGH);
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
  digitalWrite(green1, LOW);
  digitalWrite(yellow1, HIGH);
  digitalWrite(yellow2, HIGH);
  digitalWrite(red2, LOW);
  delay(5000);

  digitalWrite(yellow1, LOW);
  digitalWrite(red1, HIGH);
  digitalWrite(yellow2, LOW);
  digitalWrite(red2, LOW);
  digitalWrite(green2, HIGH);
  tone(buzzer, 500);
  delay(1000);
  noTone(buzzer);
  delay(5000);

  noTone(buzzer);
  digitalWrite(yellow2, HIGH);
  digitalWrite(yellow1, HIGH);
  digitalWrite(green2, LOW);
  digitalWrite(red1, LOW);
  delay(3000);

  digitalWrite(green1, HIGH);
  digitalWrite(yellow1, LOW);
  digitalWrite(red1, LOW);
  digitalWrite(yellow2, LOW);
  digitalWrite(red2, HIGH);
  tone(buzzer, 1000);
  delay(1000);
  noTone(buzzer);
  delay(3000);
}
````