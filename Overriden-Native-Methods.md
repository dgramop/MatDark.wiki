# where did my alert() go!?!
***
### A few old and crappy native methods have been removed and replaced. 
The scheme goes like so:
``` alert() ``` becomes a modal with our own code, but the orignal function for a normal alert box is
``` nativealert() ```

``` alert() ``` will gracefully degrade, and ``` nativealert() ``` will always work.

***
