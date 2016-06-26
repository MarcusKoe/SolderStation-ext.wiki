You have set some button values in "config.h" according to this schematic:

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


Open the serial monitor, set bautrate to `115200` and press the buttoons from top to bottom.