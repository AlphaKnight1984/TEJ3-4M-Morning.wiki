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

``

