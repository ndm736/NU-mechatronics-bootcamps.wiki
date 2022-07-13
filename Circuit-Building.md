It is possible to experience many ideas completely virtually in code, but sometimes you really need to feel a prototype to get an idea about how it will function. 3d printing has enabled use to make intricate objects quickly, and electronics prototyping is just as important and equally convenient with the right tools. Take a look at my Fall quarter class [Designing Product Interactions](https://design.northwestern.edu/courses/descriptions/495-21.html) if you are interested in the full process.  

We use a device called a breadboard to make connections between electrical components:  

![](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/breadboard.jpg)  

Underneath the plastic are rows of metal springs that grab wires to make the conductive paths:  

![](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/breadboard-clips.jpg)  

The middle of the breadboard contains two sets of 5 holes in a row that are connected, with a break in between. The sides of the breadboard, called the rails, are connected in long columns:

![](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/breadboard-layout.jpeg)  

We stick wire, the the insulation removed, into the breadboard holes to make connections. The two types of wire you'll encounter most are stranded and solid wire. Stranded wire is useful for long, flexible cables, but the strands don't plug in well. For a breadboard, always use solid wire:  

![](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/wire-comparison.jpg)  

You can buy wire kits with premade wires, but I prefer to make my wires color coded and the optimal length:  

![](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/wire-kits.jpg)  

So you will use wire cutters and strippers to make your wires as you need them:  

![](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/wirecutter.jpg)  

Take a second to make a few 2 inch wires, removing about a quarter inch, or 5mm, of insulation from each end, just enough so that the wire can be plugged into the breadboard down to the insulation. Your wire is 26 gauge, but the wire strippers may not be perfectly manufactured, so try the 24, 26, and 28 gauge holes to see what works best for you. Removing the insulation with a gauge that is too small (a larger number) will nick the wire and cause it to break, usually flush with the breadboard, making it hard to remove the broken wire.  

The instructions for building a circuit are called circuit diagrams. A circuit diagram shows what electrical connections need to be made for the circuit to work. It does not show exactly which holes in the breadboard to use, because the breadboard has many redundant holes, so you have some flexibility in your physical design.  

Let's build a few simple circuits on the breadboard.  

All circuits need a power source. In this case we will use the USB power from your laptop, provided through the USB cable and the Raspberry Pi Pico board. The USB cable provides 5V, up to 0.25A, but the Pico turns the 5V into 3.3V, so we will use 3.3V with all of our circuits. The 3.3V comes out of the Pico on pin 36:  

![](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/pico_pinout.png)  

Current will come out of the 3.3V pin, power our circuit, and then return to the battery in the ground pin. The Pico provides many ground pins, so you can choose any of them. There aren't many 3.3V holes to use, and all of our circuits will need 3.3V, so use a wire to jump 3.3V into the red power rail of the breadboard to make many more 3.3V holes. Connect the other red rail to the 3.3V rail so that you have 3.3V on both sides of the board. Do the same with ground. Use red wire for 3.3V and black wire for ground to make it easier to debug later:  

![power rails](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/breadboard-rails.jpg)  

The first circuit is a power indication LED. The long side of the LED goes to 3.3V, the short side goes to a 330 ohm resistor, and the other side of the resistor goes to ground:  

![power led diagram](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/led-sch.png)  

There are several equivalent ways to build the circuit: 

![](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/power-led-1.jpg)  

![](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/power-led-2.jpg)  

![](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/power-led-3.jpg)  

If you inert the button in series with the components, you can activate the LED with the button:  

![button led diagram and breadboard](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/led-button-sch.png)  

Many interesting circuits can be built with components, but adding a microcontroller will make the prototyping process faster. For instance, what if we wanted to turn the LED off with a button press instead of on? With a straight circuit, the diagram would need to be redesigned and the circuit rebuilt. With the microcontroller, only the code would change.  