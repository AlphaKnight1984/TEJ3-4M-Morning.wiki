Diego, Erik
````int red = 10;
int yellow = 9;
int green = 8;

void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow,OUTPUT);
  pinMode(green, OUTPUT);
}

void loop(){
  changeLights();
}

void changeLights(){
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);

  digitalWrite(yellow, HIGH);

  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH):
}

````





















































![IMG_3099](https://user-images.githubusercontent.com/131681394/234019570-211c390b-5f52-4cc1-b1df-bfcff1afb7ac.jpg)
