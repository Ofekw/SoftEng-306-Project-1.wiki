### The Carrier Queue

The carrier queue acts as a decentralised control center for the carriers, meaning it performs much of the logic for the carriers and issues them with instructions.

In order to do this, the carrier queue node needs to know the location of all the pickers as well as whether a carrier is ready to be sent on a collection run. Each picker publishes it's location and current load constantly, and the queue node stores this information in an array. Each carrier robot also stores this information. Upon noticing that a picker is ready for collection, the picker is added to a queue in the Carrier_Queue object.

![ROS](https://github.com/Ofekw/SoftEng-306-Project-1/blob/master/resources/picker_queue_interaction.png?raw=true)  
How the picker and carrier queue interact

At any point where a carrier is waiting to perform collection, it will send a request to the queue for an available picker. If there is a picker waiting for collection, the carrier queue node will send back a message containing the id of the picker which is ready for collection. This action leads the carrier queue to remove the picker id from its queue and add it to a list of pickers currently being targeted. The carrier uses this id as well as the array of picker locations. And begins a collection run.

![ROS](https://github.com/Ofekw/SoftEng-306-Project-1/blob/master/resources/kiwi_transfer.png?raw=true)  
How the carrier and carrier queue interact

Once the transfer of kiwifruit is complete, the carrier messages the queue node to tell it that the picker is now picking again, and is removed from the list of targeted pickers. After the carrier returns home, it will begin to message the Carrier_Queue for requests again.