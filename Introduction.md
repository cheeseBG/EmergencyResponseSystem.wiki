## Motivation

As IT technology advances, the use of non-contact UI through hologram or image processing is attracting attention.
As technology that detects dangerous situations by analyzing behavior with AI also emerged, I thought it would be good to create a emergency response system using a non-contact UI by reminding the minority report.

## Introduction

ERS (Emergency Response System) can monitor the situation and notify of dangerous situations through CCTV installed in the field.
The notification allows the user to detect the danger and immediately dispatch the unmanned robot to the field via hand sign.
For that, the command to be transmitted to the robot was implemented through coordinates.
Even when dispatching, the user can secure the robot's field of view in real time through the ESP Cam mounted on the unmanned robot.
When you get to the scene to some extent, you can capture scenes that require a little closer look to determine the situation.
It is possible to redisplay the captured photos in high resolution through the SR (Super Resolution) solution so that photos captured in lower resolution can be viewed more clearly.
It also provides the ability to check how many situations have been resolved once the situation has been resolved.

Demo
--------
1. Situation detection with CCTV

<img src="https://user-images.githubusercontent.com/44594201/119314654-f32c5680-bcaf-11eb-849c-673f1d1586b5.png" width=50% height=50%>
<br></br>
<br></br>
<br></br>
2. Site confirmation by dispatching unmanned robots using hand sign

<img src="https://user-images.githubusercontent.com/44594201/119315875-4357e880-bcb1-11eb-90fd-c3c6863f6116.png" width=50% height=50%>
<br></br>
<br></br>
<br></br>
3. Capturing situations you need to look closely at

4. SR function to show captured photos in high resolution

5. Check how many situations have been resolved