# Introduction
This tutorial explains how the ESP8266 (or a similar board) can subscribe to events sent from [IFTTT](iftt.com) using [AdafruitIO](https://io.adafruit.com/) broker.

As an example application we will use an application that turns an LED connected to ESP8266 board whenever a person enters or exit certain area. Exiting or entering an area will trigger a `IFTTT` applet which will publish the informataion to an `AdafruitIO` feed. An ESP8266 is subscribed to that feed, hence it will receive the change of location and turn an LED on or OFF. In this case, basically the IFTTT creates a webhook for your feeds. 

# Setting up ArduinoIO
[AdafruitIO](https://io.adafruit.com/) allows creating publish/subscribe feeds and easily connect them to Arduino, ESP8266, ESP32 or similar devices. It allows also to generate simple dashboards to test your feed by publishing events on it. In order to set up a feed which the ESP8266 can subscribe to:

1. Create an account in [AdafruitIO](https://io.adafruit.com/)
1. Create a new Feed: _Feeds_ > _view all_ > _Actions_ > create a New Feed
1. Give a name: for instance let's call it _position_
1. That's all!!! We have created a Feed. Let's now see how ESP8266 can subscribe to it

# Setting up ESP8266 code

First you should setup your Arduino environment to work with ESP8266. You can find a tutorial [in this link](https://www.instructables.com/id/Wemos-ESP8266-Getting-Started-Guide-Wemos-101/)

Next you need to install following libraries in Arduino IDE: 
* Adafruit IO Arduino
* Adafruit MQTT library 
* ArduinoHttpClient

To install a library you just need to go to _Tools_ > _Manage libraries_

The example code can be found in [this repository](https://github.com/ivanmilara/Fab-Lab-tutorials/tree/master/location_adafruitIO_IFTTT). It is important that you modify the config file (`config.h`) with the following data:

* Your WIFI SSID
* Your WIFI password
* Your Adafruit_IO username
* Your Adafruit_IO Key -> It can be obtained from the top right corner of the your [AdafruitIO Dashboard](https://io.adafruit.com/). The text reads `Adafruit IO Key`.
* The name of the AdafruitIO feed (you named it when you created it) you are using to receive data. In the config file it is named `IO_FEED_NAME`  

In addition, it is very important that you change the name

The code provided should work off-the-shelf. You would just need to modify the body of the `handleMessage`function in order to adapt it to your needs. In the example case it reads the value sent by the feed. If it is the word "Entered" it will turn on the LED connected to D1 while if the word is "Exited" will turn the LED off.

# Setting up IFTTT

1. Create an account in [IFTTT](https://ifttt.com/)
2. Search for a **service** named Adafruit and **connect** to it
3. You need to add your Adafruit account, and authorize IFTTT to access your AdafruitIO dashboard
4. Now you can create your own applet. In this case:"If you enter or exit an area" (_location service_) "then Send data to `feed_name` feed" (_Adafruit service_)
