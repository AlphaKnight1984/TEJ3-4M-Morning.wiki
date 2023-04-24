Diego, Erik
``int red = 10;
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































![IMG_3089](https://user-images.githubusercontent.com/131681394/234014932-8476cc6a-15ca-4c11-9b8f-803302129a17.jpg)
![IMG_3088](https://user-images.githubusercontent.com/131681394/234014949-1cb68001-9b65-4957-bd96-d5e17def91bc.jpg)
