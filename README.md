hello, I am Brian (16 years old)
During exam, i keep seeing people using a EXPENSIVE mp3 player around RM200 (50$), and it's not even hard to build so I said why not build one and that's what i did :)
And it was a lot of fun, pcb designing is a MUST TRY


# HOW THIS WAS MADE
I used kicad to create custom footprints and symbols and i also used online 3d model to make my pcb easier to see in the 3d simulation


# BITSTREAM what Features:
A compact mp3 player
- A df player mini for the micro sd card max 32 GB of mp3 format music
- A 2.2 inch tft screen that for display
- an encoder to adjust the volume of the music
- 4 mx cherry switches to navigate around the board
- A audio jack and a speaker for the music
- rechargeable battery

# Components needed for this project:
| | name | Amount needed|
| --- | --- | --- | 
|1.| Aduino nano| x1 |
|2.| DFPlayer Mini | x1 |
|3.| 5V capacitor | x1 |
|4.| Buck converter (XL6009) | x1 |
|5.| Charging module (Tp4056) | x1 |
|6.| 18650 rechargeable batter |x1|
|7.| 2.2 tft screen (Ili9341) |x1|
|8.| Audio jack port (cui sj-3523-smt) |x1|
|9.| Speaker (8Ω, 3W) |x1|
|10.| 1k resistor |x2|
|11.| Diode (SOD 81)| x1|
|12.| Power switch (os102011Ma1q)|x1|
|13.| Rotary Encoder (EC11E)| x1 |
|14.| Keyboard Switches (SW_Cherry MX 1U Plate)|x4|

# How to install the project
1. Download this as zip file and extract the file into your kicad porjects
2. Go to File > open Projects > open bitstream.kicad_pro
3. And now it is installed
4. Note : mp3player.pretty is all the custom files


# Versions that i went to
---
### Version 1: 
This version contains a mpu6050. Originally, i wanted to use this to make it sleep when the mp3 player is facing downward but i think it's useless.
This version is also not rechargeable.
Due to my first time using kicad, i didn't know how to use global label and stuff so my wiring is very bad
<img width="1142" height="885" alt="image" src="https://github.com/user-attachments/assets/1621b285-074c-40b8-9f7a-a46c994ec30b" />
As you can see here i suggest people to learn more about the basic's of kicad

---

### Version 2: 
Finally learn how to use global label and it took me a lot of time to do the wiring because all the wires are intertwine together
Still have the same problem as version one but it's cleaner.
<img width="1047" height="860" alt="image" src="https://github.com/user-attachments/assets/3a43d7a6-85e6-4ee8-8678-6172ed7db5ab" />
This is the pcb: 
___
<img width="414" height="614" alt="image" src="https://github.com/user-attachments/assets/84db2c6f-2c5b-41ae-b5f6-a0dd65539e1b" /><img width="510" height="620" alt="image" src="https://github.com/user-attachments/assets/af0a2c2d-1037-444e-89be-06a5dcc778f9" />

---

### Version 3: 
Deleted the mpu6050 added a buck converter and also a tp4060 to make the pcb able to charge a lipo battery but still provide steady 5V supply. 
<img width="1125" height="776" alt="image" src="https://github.com/user-attachments/assets/6eea5b6d-bd0c-43e7-a68f-4322664b7b84" />

---

<img width="500" height="842" alt="image" src="https://github.com/user-attachments/assets/fb39801a-3b0c-4fda-8b39-d991d5b9c441" /><img width="500" height="842" alt="image" src="https://github.com/user-attachments/assets/6d5f1518-b727-4538-bd30-ff095c4582f5" />


# AI DISCLOSURE
I did use some ai to ask about the safety of the project like what type of battery to use and should i add more resistor.
