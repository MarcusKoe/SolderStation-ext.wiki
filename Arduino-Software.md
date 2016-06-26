# Button Values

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

The values depend on your resistors.

Analog input goes from 0 to 1023. Lets say 1023 to **780** a save range for top button (845). Range for second button (720) is set from 779 to **680**. And so on. If you need math, take this: `value = topButton - ((topButton - lowerButton) / 2)`.

Go to `int ButtonValues[4]` and set the values:

```
int ButtonValues[4] = {780, 680, 585, 400} ;
```

The last value cannot be null. Analog input is a little _floatie_. So "no button" is from 399 to 0. Of course you can set 20 as last value.