We have created a Graphical User Interface (or GUI) for the collation and synthesis of Entity state and behaviour from all Entities that exist in the world stage.  

Using multithreading, the GUI asynchronously fetches the status for primary entities and displays them in a user readable format while the Stage and program are running. This information is updated in realtime and includes a status overview of information statistics such as total kiwifruit collected, as well as tabs for each subclass of Entity and also a laser-rangers tab to display to the user what the Robot is directly detecting with their lasers.

The GUI allows much clearer and easier observation of state than reading state through print statements to a terminal. We also found it to be extremely useful for development of Entity behaviours and debugging such behaviours and code expectations

We employed the MVC or Model-View-Controller paradigm for the major state displays. All state data is controlled and produced by the Entity threads and is consistently written to a single model. This data forms a consistent model and is read safety by different threads using the data, including the GUI threads and Webservice threads. All those threads dependent on the entity state model are notified in real time of changes in the model and thus form a consistent view of the data.


 

