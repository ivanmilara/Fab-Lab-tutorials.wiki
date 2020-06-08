# Introduction
This tutorial explains how the ESP8266 (or a similar board) can subscribe to events sent from [IFTTT](iftt.com) using [AdafruitIO](https://io.adafruit.com/) broker.

As an example application we will use an application that turns an LED connected to ESP8266 board whenever a person enters or exit certain area. Exiting or entering an area will trigger a `IFTTT` applet which will publish the informataion to an `AdafruitIO` feed. An ESP8266 is subscribed to that feed, hence it will receive the change of location and turn an LED on or OFF.

# Setting up ArduinoIO
[AdafruitIO](https://io.adafruit.com/) allows creating publish/subscribe feeds and easily connect them to Arduino, ESP8266, ESP32 or similar devices. It allows also to generate simple dashboards to test your feed by publishing events on it. In order to set up a feed which the ESP8266 can subscribe to:

1. Create an account in 

# Setting up ESP8266 code

# Setting up IFTTT
