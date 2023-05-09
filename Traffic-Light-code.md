Diego, Erik


![image](https://user-images.githubusercontent.com/131681394/234020087-759325f2-1237-49b0-9313-27ed2f7dd763.png)



````
int red = 10;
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
  delay(3000);
  
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(5000);
  
  digitalWrite(yellow, HIGH);
  delay(2000);
  
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  delay(3000);
}

``


When we finished the code the board didn't do the complete code 
it was just stuck on red, we pondered on this issue we checked
if the wiring was off it the lights were either burnt out or 
placed wrong till Erikfigured out that we didn't uploaded the code 



