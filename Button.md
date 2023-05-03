![IMG_3119](https://user-images.githubusercontent.com/131681394/235925980-c4fddd07-9f43-4fe3-8cb8-346c2d762068.jpg)

````

int red = 10;
int yellow = 9;
int green = 8;
int button = 12; // switch is on pin 12

void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow,OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(button, INPUT);
  digitalWrite(green, HIGH);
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
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(3000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(5000);

  digitalWrite(red, LOW);
  digitalWrite(yellow, HIGH);
  delay(2000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  delay(3000);
}

````