You have set some button values in "config.h". The buttons are soldered according to this schematic:

![](https://github.com/MarcusKoe/SolderStation-ext/raw/master/Pictures/Buttons1.png)

Compile and load this code into your Arduino:

```
int ButtonPin = A6;    // Button pin
int ButtonValue = 0;   // variable to store the value

void setup() {
  Serial.begin(115200);
  Serial.println("Buttons");
  pinMode(ButtonPin, OUTPUT);
}

void loop() {
  ButtonValue = analogRead(ButtonPin);
  Serial.println(ButtonValue);
  delay(1000);
}
```


Open the serial monitor, set bautrate to `115200`. Press the buttons from top to bottom:


```
0          <-- No button pressed
0
0
845        <-- top button
845
0
0
719        <-- second button
720
0
626        <-- third button
626
0
554        <-- last button
554
0
```
