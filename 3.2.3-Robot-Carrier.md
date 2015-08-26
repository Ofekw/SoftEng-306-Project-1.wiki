#The Carrier Robot  
This robot is tasked with collecting kiwifruit from the Pickers and carrying the fruit to the drop off area.
The carrier must first find the locations of the pickers. The carrier robots controlled by the Carrier_Queue node, which acts as the command center for all the carriers.

When a carrier is in its waiting state at its home position, it sends requests to the Carrier_Queue to be given a picker to collect from. The Carrier_Queue replies when a picker is available for collection, and the carrier moves in for collection.

A picker waiting for collection is stationary, so the carrier can navigate to it with less risk of collision. This movement is carried out by the standard goto function. The carrier moves across and then up the orchard row to the carrier. When in range, the carrier begins transfer and the picker gives kiwifruit to the carrier. This is achieved using its own publisher/subscriber topic, picker_kiwitransfer. The carrier then returns to its spawn point, to drop off the kiwifruit it has collected and waits for another picker to require collection.

[For more information about the Carrier_Queue](https://github.com/Ofekw/SoftEng-306-Project-1/wiki/The-Carrier-Coordination-with-the-Carrier-Queue)