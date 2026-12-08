---
Title: Version 2 Hardware
---

# Second Itertion Considerations

While the hardware of my design worked quite well, there's a few things that could be improved had I more time. Such things include: 

1. Sensor selection
1. Board design
1. Code


## Elaboration

### Sensor selection

I think that implementing an actual hall effect flow sensor in addition to the photoresistor would make it more effective in detecting the flow of liquid. 

### Board Design
 
The size of this board was a little ungainly, and could very easily be slimmed down. I could've also used SMD components to make much more compact. This would make it easier to package in a device such as one on a kitchen countertop. 

### Code

There were only two states given to the master board: flowing and not flowing. With the addition of a hall effect flow sensor, I could track flow rate to make sure its within an acceptible range and send out more states to the master board based on these assesements. For example, if the flow is too low, it could signify a jam and the master board could take according action. 

