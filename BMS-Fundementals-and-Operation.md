## Abstract
The BMS is one of the 3 main "sub-projects" that are a part of the bike. The board PCB was custom designed by myself (with the help of some co-workers at my summer internship) over a roughly 2 month period.

The PCB aspect was required to perform in accordance with the following parameters:
* Work with 20 cells (84v max)
* Drain and measure cells individually
* High accuracy
* "Relatively" small size
* Indicator LEDs
* Serial communication with a microprocessor

The PCB, however, is not the entire BMS. A dedicated microprocessor is the other half of the picture.

For this task, I have selected the Adafruit Grand Central boasting a powerful SAMD51 with plenty of GPIOs to go around. Another reason I chose this board is because of its CircuitPython functionality. I would consider myself an advanced Python user and would find it much easier to program in Python rather than Arduino C++.