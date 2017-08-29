![Modified Energia TM4C1294 pinmap with MRDT PWM libraries](http://i.imgur.com/jL9XM0z.jpg)

Right click -- open in new tab to see better

Don't forget that if you're using Hardware PWM reading, you need to use Hardware PWM writing, as the energia natural library for pwm writing uses the components the hardware pwm library uses.