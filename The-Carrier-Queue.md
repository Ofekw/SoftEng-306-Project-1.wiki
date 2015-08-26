### The Carrier Queue

The carrier queue acts as a decentralised control center for the carriers, meaning it performs much of the logic for the carriers and issues them with instructions.
In order to do this, the carrier queue node needs to know the location of all the pickers as well as whether a carrier is ready to be sent on a collection run. 
To capture this we have 3 lists
* Picker information list - A list that contains the x, y positions, and load of the pickers
* The picker queue - A queue that has the ids of pickers that are full
* The targeted list - A list that contains the ids of pickers that have carriers which are moving towards them for collection

Each picker continuously publishes it's location and current load, which is stored in the picker information list. Each carrier robot also stores this information. Upon noticing that a picker is ready for collection, the picker id is added to the picker queue in the carrier queue object.

### How the picker information interacts with carrier
![ROS](https://github.com/Ofekw/SoftEng-306-Project-1/blob/master/resources/picker_queue_interaction.png?raw=true)  

At any point where a carrier is waiting to perform collection, it will send a request to the carrier queue for an available picker, which checks the picker queue. If there is a picker waiting for collection, the carrier queue node will send back a message containing the id of the picker which is ready for collection. This action leads the carrier queue to remove the picker id from its picker queue and add it to the targeted list. The carrier uses this id as well as the array of picker locations. And begins a collection run.

### How the carrier and carrier queue interact  
![ROS](https://github.com/Ofekw/SoftEng-306-Project-1/blob/master/resources/kiwi_transfer.png?raw=true)  

Once the transfer of kiwifruit is complete, the carrier messages the queue node to tell it that the picker is now picking again, and is removed from the targeted pickers list. After the carrier returns home, it will begin to message the carrier queue for requests again.