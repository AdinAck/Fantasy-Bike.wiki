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

## Intro to Battery Management
There are many misconceptions as to the definition of a BMS, here are some examples:

### Balance Boards
Balance boards have no computational ability or customization. Balance boards will shunt cells that reach a threshold voltage (usually 4.2v). These boards are horribly unreliable and usually drain cells very slowly, often leading to overcharging.

### True Battery Management Systems
Battery Management systems monitor and regulate battery cells. They are controlled by an MCU and thus allow for full programmability and safety features. There are many different methods of battery management, [this](https://en.wikipedia.org/wiki/Battery_management_system) Wikipedia article goes more in-depth. The 2 main categories for balancing cells are _passive_ and _active_ balancing. A passive system uses resistors to create heat, active systems use transformers to redirect current from the most charged cells to the least, thus wasting significantly less power.

## How My BMS Operates
