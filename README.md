# 261439X-2AIFIO-AT3-AppraisalThornton

// this is all of the code for the arm that is used to work with it 

#include <SPI.h>
#include "mcp_can.h"
#include <TFT_eSPI.h>
#include <Bluepad32.h>
#include <Adafruit_PWMServoDriver.h>
#include <Wire.h>
// you need all of these librarys if you ar using a CAM bus in the project or esp32 and a PWM servo driver

// Status values
bool isConnected = false;

bool needsUpdate = true;


// --------------------------------------------------------------------------------
// Controller config

ControllerPtr myControllers[BP32_MAX_GAMEPADS];
bool hasConnectedController = false;

Adafruit_PWMServoDriver pwm = Adafruit_PWMServoDriver();
// Depending on your servo make, the pulse width min and max may vary, you
// want these to be as small/large as possible without hitting the hard stop
// for max range. You'll have to tweak them as necessary to match the servos you
// have!
#define SERVOMIN  175 // This is the 'minimum' pulse length count (out of 4096)
#define SERVOMID  375
#define SERVOMAX  575// This is the 'maximum' pulse length count (out of 4096)
#define USMIN  600 // This is the rounded 'minimum' microsecond length based on the minimum pulse of 150
#define USMAX  2400 // This is the rounded 'maximum' microsecond length based on the maximum pulse of 600
#define SERVO_FREQ 50 // Analog servos run at ~50 Hz updates

#define I2C_SDA 21
#define I2C_SCL 22

#define ROTATION_SERVO_MID 310
#define ROTATION_SERVO_MAX 370
#define ROTATION_SERVO_MIN 250

#define ROTATION_SERVO 0
uint16_t rotationServoPosition = ROTATION_SERVO_MID;
#define LOW_PIVIT_LEFT 1
uint16_t lowPivitLeft = SERVOMID;
#define LOW_PIVIT_RIGHT 2
uint16_t lowPivitRight = SERVOMID;

uint16_t lowPivitServoPosition = ROTATION_SERVO_MID;
#define UPPER_PIVIT 3
uint16_t upperPivit = ROTATION_SERVO_MID;
#define STOP_PULES 1500
//uint16_t STOP_PULES;
//#define processControllers

// our servo # counter
uint8_t servonum = 0;

// --------------------------------------------------------------------------------

void setup(void) {
  Serial.begin(115200);  // Initialize serial communication
  Serial.println("Control Unit started");

  Serial.printf("Firmware: %s\n", BP32.firmwareVersion());
  const uint8_t* addr = BP32.localBdAddress();
  Serial.printf("BD Addr: %2X:%2X:%2X:%2X:%2X:%2X\n", addr[0], addr[1], addr[2], addr[3], addr[4], addr[5]);

  // Setup the Bluepad32 callbacks
  BP32.setup(&onConnectedController, (&onDisconnectedController));

  // "forgetBluetoothKeys()" should be called when the user performs
  // a "device factory reset", or similar.
  // Calling "forgetBluetoothKeys" in setup() just as an example.
  // Forgetting Bluetooth keys prevents "paired" gamepads to reconnect.
  // But it might also fix some connection / re-connection issues.
  BP32.forgetBluetoothKeys();

  // Enables mouse / touchpad support for gamepads that support them.
  // When enabled, controllers like DualSense and DualShock4 generate two connected devices:
  // - First one: the gamepad
  // - Second one, which is a "virtual device", is a mouse.
  // By default, it is disabled.
  BP32.enableVirtualDevice(false);

  Serial.println("Bluetooth ready");

  Wire.begin(I2C_SDA, I2C_SCL);

  Serial.println("Wire ready");
 
  pwm.begin();
  pwm.setPWMFreq(50);  // standerd servo freq

  Serial.println("PWM set");

   // start bluepad32
//  Bluepad32::init();

  delay(10);
}

//-----------------------------------------------------------------------------------

//class run_servo_0
/*
void run_servo_0()
{
  // servo input lenths
  #define SERVO_MIN 150 // min pules (0 deg)
  #define SERVO_MAX 600 // max plus (180 deg)
}
*/




//-----------------------------------------------------------------------------------
void loop() {
  unsigned long currentMillis = millis(); // Get the current time
 
  bool dataUpdated = BP32.update();
  if (dataUpdated) {
    processControllers();
  }
 
  delay(5);  // Delay for simplicity

  Serial.println(rotationServoPosition);
  pwm.setPWM(ROTATION_SERVO, 0, rotationServoPosition);
 
  Serial.print("Pivert ");
  Serial.println(lowPivitLeft);
  Serial.print("Setting servo to stop position (");
  Serial.print(STOP_PULES);
  Serial.println(" us)");
  Serial.println(lowPivitLeft);
  Serial.println(lowPivitRight);
  Serial.println(upperPivit);
  pwm.setPWM(LOW_PIVIT_LEFT, 0, lowPivitLeft);
  pwm.setPWM(LOW_PIVIT_RIGHT, 0, lowPivitRight);
  pwm.setPWM(UPPER_PIVIT, 0, upperPivit);


  //delay(1000);
/*
  // Drive each servo one at a time using setPWM()
  Serial.println(servonum);
  for (uint16_t pulselen = SERVOMIN; pulselen < SERVOMAX; pulselen++) {
    pwm.setPWM(servonum, 0, pulselen);
  }

  delay(500);
  for (uint16_t pulselen = SERVOMAX; pulselen > SERVOMIN; pulselen--) {
    pwm.setPWM(servonum, 0, pulselen);
  }

  delay(500);


  servonum++;
  if (servonum > 7) servonum = 0; // Testing the first 8 servo channels
  */
}


// --------------------------------------------------------------------------------


// This callback gets called any time a new gamepad is connected.
// Up to 4 gamepads can be connected at the same time.
void onConnectedController(ControllerPtr ctl) {
    bool foundEmptySlot = false;
    for (int i = 0; i < BP32_MAX_GAMEPADS; i++) {
        if (myControllers[i] == nullptr) {
            Serial.printf("CALLBACK: Controller is connected, index=%d\n", i);
            // Additionally, you can get certain gamepad properties like:
            // Model, VID, PID, BTAddr, flags, etc.
            ControllerProperties properties = ctl->getProperties();
            Serial.printf("Controller model: %s, VID=0x%04x, PID=0x%04x\n", ctl->getModelName().c_str(), properties.vendor_id,
                           properties.product_id);
            myControllers[i] = ctl;
            foundEmptySlot = true;
            hasConnectedController = true;
            break;
        }
    }
    if (!foundEmptySlot) {
        Serial.println("CALLBACK: Controller connected, but could not found empty slot");
    }
}

void onDisconnectedController(ControllerPtr ctl) {
    bool foundController = false;

    for (int i = 0; i < BP32_MAX_GAMEPADS; i++) {
        if (myControllers[i] == ctl) {
            Serial.printf("CALLBACK: Controller disconnected from index=%d\n", i);
            myControllers[i] = nullptr;
            foundController = true;
            hasConnectedController = false;
            needsUpdate = true;
            break;
        }
    }

    if (!foundController) {
        Serial.println("CALLBACK: Controller disconnected, but not found in myControllers");
        hasConnectedController = false;
        needsUpdate = true;
    }
}

void dumpGamepad(ControllerPtr ctl) {
Serial.printf(
        "idx=%d, dpad: 0x%02x, buttons: 0x%04x, axis L: %4d, %4d, axis R: %4d, %4d, brake: %4d, throttle: %4d, "
        "misc: 0x%02x, gyro x:%6d y:%6d z:%6d, accel x:%6d y:%6d z:%6d\n",
        ctl->index(),        // Controller Index
        ctl->dpad(),         // D-pad
        ctl->buttons(),      // bitmask of pressed buttons
        ctl->axisX(),        // (-511 - 512) left X Axis
        ctl->axisY(),        // (-511 - 512) left Y axis
        ctl->axisRX(),       // (-511 - 512) right X axis
        ctl->axisRY(),       // (-511 - 512) right Y axis
        ctl->brake(),        // (0 - 1023): brake button
        ctl->throttle(),     // (0 - 1023): throttle (AKA gas) button
        ctl->miscButtons(),  // bitmask of pressed "misc" buttons
        ctl->gyroX(),        // Gyro X
        ctl->gyroY(),        // Gyro Y
        ctl->gyroZ(),        // Gyro Z
        ctl->accelX(),       // Accelerometer X
        ctl->accelY(),       // Accelerometer Y
        ctl->accelZ()        // Accelerometer Z
    );
}

void processGamepad(ControllerPtr ctl) {
    // There are different ways to query whether a button is pressed.
    // By query each button individually:
    //  a(), b(), x(), y(), l1(), etc...

    //x = ctl->axisX();

    // Move Rotation Servo
    if (ctl->axisRX() < -255) {
      rotationServoPosition -= 1;
      if (rotationServoPosition < SERVOMIN) rotationServoPosition = SERVOMIN;
    }
    if (ctl->axisRX() > 255) {
      rotationServoPosition += 1;
      if (rotationServoPosition > SERVOMAX) rotationServoPosition = SERVOMAX;
    }

//{
    // Move low pivit servo
  //  if (ctl->axisRY() < -255) {
     // lowPivertRight = ROTATION_SERVO_MAX;
      //lowPivertLeft = ROTATION_SERVO_MIN;
    //}
    //else if (ctl->axisRY() > 255) {
      //lowPivertLeft = ROTATION_SERVO_MAX;
      //lowPivertRight = ROTATION_SERVO_MIN;
    //}
    //else {
     
     // lowPivertLeft = ROTATION_SERVO_MID;
      //lowPivertRight = ROTATION_SERVO_MID;
    //}


   // Move upper pivit
    //if (ctl->axisX() < -255) {
      //upperPivit = ROTATION_SERVO_MIN;
    //}
    //else if (ctl->axisX() > 255) {
      //upperPivit = ROTATION_SERVO_MAX;
    //}
   // else {
     
    //  upperPivit = ROTATION_SERVO_MID;
 //   }
     
//    }

    // Move low pivit servos
    if (ctl->axisRX() < -255) {
      rotationServoPosition -= 1;
      if (lowPivitLeft < SERVOMIN) lowPivitLeft = SERVOMIN;
    }
    if (ctl->axisRX() > 255) {
      rotationServoPosition += 1;
      if (lowPivitLeft > SERVOMAX) lowPivitLeft = SERVOMAX;
    }
   
   
    if (ctl->axisRY() > 255) {
      lowPivitRight -=1;
      lowPivitLeft += 1;
      if (lowPivitRight < SERVOMIN)lowPivitRight = SERVOMIN;
       if (lowPivitLeft > SERVOMAX) lowPivitLeft = SERVOMAX;
      }
    if (ctl->axisRY() <-255) {
      lowPivitRight +=1;
      lowPivitLeft -= 1;
       if (lowPivitRight > SERVOMAX) lowPivitRight = SERVOMAX;
      if (lowPivitLeft < SERVOMIN)lowPivitLeft = SERVOMIN;
    }
   

    // Move upper pivit

    // Move Rotation Servo
    if (ctl->axisX() < -255) {
      upperPivit -= 1;
      if (upperPivit < SERVOMIN) upperPivit = SERVOMIN;
    }
    if (ctl->axisX() > 255) {
      upperPivit += 1;
      if (upperPivit > SERVOMAX) upperPivit = SERVOMAX;
    }
   
   

    if (ctl->a()) {
        static int colorIdx = 0;
        // Some gamepads like DS4 and Dual Sense support changing the color LED.
        // It is possible to change it by calling:
        switch (colorIdx % 3) {
            case 0:
                // Red
                ctl->setColorLED(255, 0, 0);
                break;
            case 1:
                // Green
                ctl->setColorLED(0, 255, 0);
                break;
            case 2:
                // Blue
                ctl->setColorLED(0, 0, 255);
                break;
        }
        colorIdx++;
    }

    if (ctl->b()) {
        // Turn on the 4 LED. Each bit represents one LED.
        static int led = 0;
        led++;
        // Some gamepads like the DS3, DualSense, Nintendo Wii, Nintendo Switch
        // support changing the "Player LEDs": those 4 LEDs that usually indicate
        // the "gamepad seat".
        // It is possible to change them by calling:
        ctl->setPlayerLEDs(led & 0x0f);
    }

    if (ctl->y()) {
        // Some gamepads like DS3, DS4, DualSense, Switch, Xbox One S, Stadia support rumble.
        // It is possible to set it by calling:
        // Some controllers have two motors: "strong motor", "weak motor".
        // It is possible to control them independently.
        ctl->playDualRumble(0 /* delayedStartMs */, 250 /* durationMs */, 0x80 /* weakMagnitude */,
                            0x40 /* strongMagnitude */);
    }

    if (ctl->b()) {
        // Some gamepads like DS3, DS4, DualSense, Switch, Xbox One S, Stadia support rumble.
        // It is possible to set it by calling:
        // Some controllers have two motors: "strong motor", "weak motor".
        // It is possible to control them independently.
        ctl->playDualRumble(0 /* delayedStartMs */, 250 /* durationMs */, 0x80 /* weakMagnitude */,
                            0x40 /* strongMagnitude */);
    }

    // Another way to query controller data is by getting the buttons() function.
    // See how the different "dump*" functions dump the Controller info.
    //dumpGamepad(ctl);
}


void processControllers() {
    for (auto myController : myControllers) {
        if (myController && myController->isConnected() && myController->hasData()) {
            if (myController->isGamepad()) {
                processGamepad(myController);
            } else {
                Serial.println("Unsupported controller");
            }
        }
    }
}
