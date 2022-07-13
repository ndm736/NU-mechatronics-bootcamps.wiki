Computers store code and data in memory as binary numbers. There are a variety of languages to program a computer to do something, like low level assembly language, mid level C, and high level Java and Python.  

![Python](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/python-logo.png)  

The language with the most hype right now is [Python](https://www.python.org/), which has a large user base and lots of tutorials online. You can get up and running very quickly in Python, and do things like data processing, graphics, and most recently, run code on a microcontroller.  

Python can be a pain to install on your computer, so I've asked you to install a program called [Mu](https://codewith.mu/) (pronounced "moo") which installs both Python 3 and a text editor for you to write and run code with.  

![Moo](https://github.com/ndm736/NU-mechatronics-bootcamps/blob/main/img/mu.png)  

Mu is designed to get you going ASAP, which usually means that it might be harder to do more complicated things in the future, but for a beginner Mu is perfect.  

Open Mu, and in the top left corner, change the Mode to Python 3. Python is an interpreted language, meaning that each line of code is run compiled as it is run, unlike programs in C or C++ where all the code is compiled together to make a program. This makes Python code run much slower than C, but our computers are so fast that you won't be able to tell.  

Because the code is interpreted we can write it one line at a time and test as we go. In Python, this method is called Read Evaluate Print Loop, or REPL. Hit the REPL button in the middle of the menu bar and you can interact with Python directly.  

Think of REPL as an advanced graphing calculator. Try doing math. Make a variable and assign it a value and do some math on it. Note that you can make a variable, then reassign it a new value of a different type, like from an integer to a floating point number to a string, Python doesn't care! It is a lot like Matlab in that way. Check out all of the standard [Python operations](https://www.w3schools.com/python/python_operators.asp).  

Python actually has a very limited set of [standard functions](https://docs.python.org/3/library/functions.html). The power of Python comes from additional libraries that can be added with the import command. To see the libraries you have, type pip list. For example, there are lots of math functions in the library [numpy](https://numpy.org/).  

Type import numpy, and then 