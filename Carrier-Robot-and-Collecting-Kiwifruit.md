#The Carrier Robot  
This robot is tasked with collecting kiwifruit from the Pickers and carrying the fruit to the drop off area.
The carrier must first find the locations of the pickers. In order to accomplish this, the picker robot regularly publishes its ID, location and it's current number of kiwifruit. 

This is published on the pickerPosition topic. The carrier robot saves this information to an array, which it can then use to figure out if a picker needs collecting from. This is achieved by checking if the robot's current inventory is equal to the maximum inventory.

A picker waiting for collection is stationary, so the carrier can navigate to it with less risk of collision. This movement is carried out by the standard goto function. The carrier moves across and then up the orchard row to the carrier. When in range, the carrier begins transfer and the picker gives kiwifruit to the carrier. This is achieved using a different publisher/subscriber topic, picker_kiwitransfer. The carrier then returns to its spawn point, to drop off the kiwifruit it has collected and waits for another picker to require collection.