Our simulation has many different entities and all of them has some sort of communication via topics. Below is an image of all of our topics and nodes using the recommended amount of entities: 3 pickers, 2 carriers, 1 worker, 1 animal and 1 visitor. Created from rqt_graph

### All Entities Rosgraph
![All Entities Rosgraph](https://github.com/Ofekw/SoftEng-306-Project-1/blob/master/resources/all-entities-rosgraph.png?raw=true)
The first thing to take notice of is the node /stageros. This is the stage of the environment and every entity has some for of communication with it.
* cmd_vel is the command velocity and is the movement instructions sent from an entity to a stage
* odom is a message from the stage to an entity which describes it's position and direction
* base_scan is a message from the stage relating to the laser callback for that object

### Worker and Robots Rosgraph
![Worker and Robots Rosgraph](https://github.com/Ofekw/SoftEng-306-Project-1/blob/master/resources/worker-and-robots-rosgraph.png?raw=true)
Now only having 1 worker, picker, carrier and the carrier queue, it is much easier to see the topics without getting overwhelmed. 
* The worker is subscribed to the picker_position topic in order to find out if it should navigate out of a row a picker is already occupying.


