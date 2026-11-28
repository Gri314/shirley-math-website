BRAIN.md

# Brain
*What am I doing right now? What was I doing next?*

Unfortunately for me, this might be necessary. Just a way to stay on task while working. I need to look back sometimes and see that I was actually doing something. 

# RIGHT NOW I AM
Writing script for the canvas element to act like a tv-screen, with packets as pixels

Attempting to create a canvas item with the help of Gemini

Trying to get Sublime to recognize `.astro` files for ease of reading (HTML is a nightmare, oh my God)

Updating the work list to include changes

Theorycrafting a cell automata animation style for HTML5
>	canvas item is probably best. from html5. control pixels
>	sort pixels into packets. Packets can get a size somehow
>	packet size is equivalent to pixel size that you manage 
>		this means packets are between canvas size and single pixel size
>	packet regions are inscribed with a certain data type
>		each gets 1 float 32. Supposedly this is fast enough
>		strength ranges from 0 to 1 (completely off completely on)
>		store them all in some packed array using JS
>		read each array as a frame
>	alter the generate frames using a separate algorithm
