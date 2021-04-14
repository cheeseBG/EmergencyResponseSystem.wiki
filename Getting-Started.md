### Installation
1. Clone this repository

   ~~~
   git clone https://github.com/cheeseBG/EmergencyResponseSystem.git 
   ~~~

2. Install the requirements
   
   ~~~
   pip install -r requirements.txt
   ~~~

### Setting
1. ESP32-CAM setting
 
      * Connect your **ESP32-CAM** to laptop and open `/Arduino_RC/RC_car/RC_car.ino`, <br/>
      change `ssid`, `password` string variables with your ***wifi ssid*** and ***wifi password*** (line 24, 25)
      * If wifi is connected, you can obtain the ESP32-CAM ***IP address*** from the Arduino serial monitor

2. ESP32-CAM URL setting

      * Assign ESP32-CAM ***IP address*** to variable `url` at `main.py` (line 25)
 
3. Connect webcam to laptop

      * ERS uses two cameras, a ***built-in camera in the laptop*** for hand sign and a ***webcam*** for on-site surveillance(cctv).

### Run
1. Run `main.py`
2. From a web browser, access the ESP32-CAM IP address.