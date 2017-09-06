## Welcome to the Arduino-InCaseIForget wiki!
***
### Uploading a series of numbers from an Uno or Due Arduino to Processing and writing them to a file.
_Note: this will probably work with other Arduinos as well_
* Code for the Arduino:
```C
int i = 0;

void setup() 
{
  //initialize serial communications 
  Serial.begin(115200);              // 115200 baud rate is for a Due;
                                     // 9600 is for an Uno

  for (int j = 0 ; j < 6 ; j++)
  {
    Serial.println(i);
    i += 10;
    delay(1000);
  }
}

void loop()
{
}
```

* Code for Processing:
```Processing
import processing.serial.*;

//
// based on the following tutorial
//
// https://learn.sparkfun.com/tutorials/connecting-arduino-to-processing/to-processing

Serial myPort;  // Create object from Serial class
PrintWriter output;  // writes the data to the file

String val;     // Data received from the serial port

void setup()
{
  String portName = Serial.list()[0];
  myPort = new Serial(this, portName, 115200);
  output = createWriter( "DueData.txt" );
}

void draw()
{
/* RW Note: this draw method repeats the string read in to Processing's console
  if ( myPort.available() > 0) 
  {  // If data is available,
  val = myPort.readStringUntil('\n');         // read it and store it in val
  } 
  println(val); //print it out in the console
*/
}


void serialEvent(Serial myPort)
{
  try
  {
    val = myPort.readStringUntil('\n'); 
    if (val!= null)
    { 
      val = trim(val);
      println(val);                      // Prints data to Processing's Console
      output.println(val);               // Prints the data to 'DueData.txt'
      if (Integer.parseInt(val) == 50)
      {
        output.flush();                  // Writes the remaining data to the file
        output.close();                  // Closes the file
        exit();                          // Stops the Processing program
      }
    }
  }
  catch(RuntimeException e)
  {
    e.printStackTrace();
  }
}
```
The Processing program starts the firmware running in the Arduino.
***
## Error on loading a program to an Arduino Due

Tried to load a Blinky programme to an Arduino Due, but got the following message:
```
Arduino: 1.8.4 (Windows 10), Board: "Arduino Due (Programming Port)"

cc1plus.exe: fatal error: opening output file preproc\ctags_target_for_gcc_minus_e.cpp: Permission denied

compilation terminated.

exit status 1
Error compiling for board Arduino Due (Programming Port).

This report would have more information with
"Show verbose output during compilation"
option enabled in File -> Preferences.
```
This was solved by reinstalling the Arduino IDE.
***
## Print Arduino IDE files
Printing the code from the Arduino is not very satisfactory. This method gives a better print-out even though it can take some effort in doing so.
* In the IDE:
  * Edit > Copy as HTML

* In Notepad++
  * Paste into a new file
  * Save as an .html file

* In Web-broswer
  * Open file
  * Print as required
***
## 'expected primary-expression before' examples
The following error message:
```
TestFFR_to_FPGAsplit:154: error: expected primary-expression before 'iniValFPGA'

   test3a_pass = test3a_testIDsetForCAN_id(uint8_t iniValFPGA, uint8_t iniValCAN);

                                                   ^
```
...was a result of leaving in the 'uint8_t':
```C
  test3a_pass = test3a_testIDsetForCAN_id(uint8_t iniValFPGA, uint8_t iniValCAN);
```
***
## Difficulties with using the USB with the Arduino IDE

The following message was displayed in the Arduino IDE's console:
```
processing.app.debug.RunnerException
	at cc.arduino.packages.uploaders.SerialUploader.uploadUsingPreferences(SerialUploader.java:160)
	at cc.arduino.UploaderUtils.upload(UploaderUtils.java:78)
	at processing.app.SketchController.upload(SketchController.java:713)
	at processing.app.SketchController.exportApplet(SketchController.java:686)
	at processing.app.Editor$DefaultExportHandler.run(Editor.java:2135)
	at java.lang.Thread.run(Thread.java:745)
Caused by: processing.app.SerialException: Error touching serial port 'COM10'.
	at processing.app.Serial.touchForCDCReset(Serial.java:99)
	at cc.arduino.packages.uploaders.SerialUploader.uploadUsingPreferences(SerialUploader.java:144)
	... 5 more
Caused by: jssc.SerialPortException: Port name - COM10; Method name - openPort(); Exception type - Port busy.
	at jssc.SerialPort.openPort(SerialPort.java:164)
	at processing.app.Serial.touchForCDCReset(Serial.java:93)
	... 6 more
```
This occurred due to the Arduino's Serial Monitor already being open in another instance of the Arduino's IDE. Closing the Serial monitor and re-uploading the sketch overcame this issue.