first, I read about some demos that use LED displays or pins on MicroBit official website.
<br/> after having some brief ideas of how MicroBit works, I look into the python documentation of Microbit bit, in-depth what exactly function I should use.
<br/> and then I tried to run some snippet of python on Microbit python editor, see if individual functions work.
<br/> then it's time to assemble
<br/> I am not interested in designing the whole game logic, so I found some code on Github. And made some changes to it so I will be able to work the way I wanted on Microbit.
<br/> looking at the code, I first spent some time studying it and ran it on my Powershell. Then, I figured out that I will just need to change how the program receives input, how it gives a message, how it waits for a response, and how it will display the board. 
<br/> so based on that, I modified the way it's displayed so it will display on MicroBit, and how it gets inputs so it will read signals from the nine buttons, and how it will wait if it doesn't receive any signals, and it will display a welcome and result message.