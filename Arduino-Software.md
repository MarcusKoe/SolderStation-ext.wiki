# Needed libarys

http://fastled.io/

https://github.com/adafruit/Adafruit-GFX-Library

https://github.com/adafruit/Adafruit-ST7735-Library

https://github.com/JChristensen/DS3232RTC

http://www.pjrc.com/teensy/td_libs_Time.html


# Button Values

If you have no buttons, connect A6 with the 22k resistor to ground.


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

The last value cannot be null. Analog input is a little bit _floatie_. So "no button pressed" is from 399 to 0. Of course you can set 20 as last value.


# Configuration

Tthere is no way to change settings without recompile the software.

Example, Changing `Unit` from `Celsius` to `Fahrenheit`. Change the second value from 0 to 2:

```
int configuration[14] = {
							0,		// 0 Language - 0 Deutsch, 1 English
							0,		// 1 Unit - 0 Celsuis, 1 Kelvin, 2 Fahrenheit
							1,		// 2 Poti direction 0 or 1
							64,		// 3 Display Brightness Normal 0 - 255
							10,		// 4 Display Brightness StandBy 0 - 255
							900,	// 5 Time to tempdrop
							900,	// 6 Time from tempdrop to Buzzer
							255,	// 7 MaxPWM 0 - 255
							450,	// 8 Maximum Temp
							255,	// 9 StatusLEDBrightnes - Soldering
							50,		// 10 StatusLEDBrightnes - StandBy
							250,	// 11 StandbyTemp
							50,		// 12 Burntime, temperature increase during Burntime
							4		// 13 Seconds Burntime
} ;
```

# Set RTC time

There are two ways to set the time. First way is change the code and recompile the software. Second way is to use the buttons.

First way:

```
void SetupRTC(){
	//setTime(12, 7, 0, 15, 5, 2016); // Set Time in RTC
    //RTC.set(now());
    //delay(500);
    setSyncProvider(RTC.get);   // get time from the RTC
    setSyncInterval(30007);
	if(timeStatus() != timeSet) {
        Serial.println("Unable to sync with the RTC");
        setTime(12, 58, 10, 22, 12, 2016); 
    } else {
        Serial.println("RTC has set the system time"); 
    }
}
```

The DS3231 RTC is a very cheap and good RTC (Real Time Clock). Much better as DS1307.

For set the time, uncomment the first three lines in the function `void SetupRTC()`.

```
setTime(12, 7, 0, 15, 5, 2016); // Set Time in RTC
RTC.set(now());
delay(500);
```

Compile, wait a few seconds, comment the lines and recompile.


Second way:

Press min. 3 seconds button 4. Now you can set with button 1 to 3 the hour, minute and seconds. The new time is saved immediately.
