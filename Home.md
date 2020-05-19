# Future Fortune

## Zodiac Scene
The Choregraphe-App: `scenes/tablet_zodiac_app`. For adjusting the dialog edit the file 
```
scenes/tablet_zodiac_app/zodiac/zodiac_enu.top
```
Documentation for the QiChat Dialog can be found here:  
http://doc.aldebaran.com/2-5/naoqi/interaction/dialog/aldialog_syntax_toc.html

## Examples for Animated Speech
```
^start(animations/Stand/Emotions/Negative/Anxious_1)
Wait?! 
\pau=1000\ 
Who is here?
^wait(animations/Stand/Emotions/Negative/Anxious_1)

Oh, I see it's you! 

\pau=1000\

Let me show you a helicopter!

^run(animations/Stand/Waiting/Helicopter_1)

Did you like it?
```

## Resources for programming Pepper

### Useful Paper-Repositoreis Repositories
  * https://github.com/softbankrobotics-labs
  * https://github.com/softbankrobotics-research
  * https://github.com/aldebaran
  * https://github.com/pepperhacking

### Pepper Mailinglist / Group
  * https://groups.google.com/forum/?fromgroups#!forum/ros-sig-aldebaran

### NaoQi 2.5 Documentation 
http://doc.aldebaran.com/2-5/index_dev_guide.html

### Choregraphe 
https://developer.softbankrobotics.com/pepper-qisdk/lessons/mastering-pronunciation
https://developer.softbankrobotics.com/pepper-qisdk/lessons/mastering-pronunciation/basic-tweaks
https://developer.softbankrobotics.com/pepper-qisdk/lessons/mastering-pronunciation/advanced-tweaks

### Lessons for Speech on Pepper
https://developer.softbankrobotics.com/pepper-qisdk/lessons/mastering-pronunciation/basic-tweaks 

### Playful
  * http://vincentberenz.is.tuebingen.mpg.de/videos.html
  * https://arxiv.org/pdf/1903.01352.pdf
  * https://github.com/vincentberenz/playful


## TODO
 * [ ] remote web "dialog"
 * [ ] Chestscreen tests
 * [ ] dynamic behavior
   * [ ] "ice puck behavior"
   * [ ] leading by hand
   * [ ] turn away / turn towards 
 * [ ] check out
   * [ ] remote control app (can we directly control arms - not animation)


## Notes on Versions

* current Version of Pepper for Academic purposes is using NaoQi 2.5
* the new Version for commercial use uses the new NaoQiSDK and NaoQi 2.9 
  * NaoQiSDK works on the tablet
  * NaoQi 2.9 runs on the main computer
  * it seems no direct access to the main computer is possible




## Code

### Configure WiFi for the Tablet (Python API)
```python
from naoqi import ALProxy

tablet = ALProxy("ALTabletService", "localhost", 9559)

tablet.configureWifi("wpa","SSID","password")
tablet.connectWifi("SSID")

tablet.resetTablet()
tablet.showWebview("http://google.com")
```