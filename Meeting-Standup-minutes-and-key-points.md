## 28/07/2015 

Agreed to use Python for the project. Haseeb, Carlo and Harry managed to convert existing C++ files to Python as starting point.

Lots of design discussions with group. Ofek to write up project plan. Everyone to get familiar with ROS.

Agreed on core plan and expected functionality. 

Agreed upon git standards. (Ofek to write up in wiki)

Everyone got their dev environments up, using Python IDE

Ofek - to setup github and invite everyone.

Harry - to make original base commit for master branch.

## 31/07/2015
#To-do
Jared and Alex - Move to function 

- finding closest carrier

Haseeb - Robot to entity code refactoring

			- Entity contains movement functions

Harry - Movement

		- To coordinate

		- Rotate

Ofek - Project plan

     - Map placeholder, so that others can start working on navigation and collision 

     - Object Models

Carlo - General bug fixes

Patrick - Build script

	- Collision management

		- Stopping

		- Prevention

Gregg - Collision with Pat

		-Sensors change height

Discussed safe zone for spawning

Movement - Diagonal vs up then across

## 04/08/2015
#To-do
Key points discussed: Follow wall for path finding
Use laser to keep something on left hand side
This will trace out the whole domain, simple maze solver style

Patrick - Movement of pickers around trees

			-Picking kiwi 

Alex and Jared - Collector Robot

				-Transfer kiwi fruit

Ofek and Gregg - Config world generation and world assets, configurable spawning of robots, entities and orchard number

Harry - GUI Overlay

Haseeb - Collision with moving entities

Carlo - moving entities - Workers, Visitors and Dogs

##7/8/2015
ROS meeting 4
#What we did this week
Patrick - 	 Ai moving around world

 		 merging broke?

 		 can start anywhere, will run around the walls

Alex and Jared - Picker and carrier classes

				- Carrier logic
 
				-Problem which carlo resolved

Ofek - Worked on config file

		- Rows generate into world file using script

Harry - No 3.4 python, 2.7.6 is key

		- Enumified stuff
		- GUI, needs multi threading.

			still working on. noone likes multithreading . nly GUI or ros can run at one time

Haseeb - Moving object collision

		- May already work with pats ai

		- waits set amount of time to see if dynamic

Greg - Create multiple robot nodes from config

		- Python code that creates and deletes temp python files

		-Only one file to run robots

		-Working with Ofek to make everything configurable

Carlo - Human/ animal classes

		- Random navigation working well (unless corner)

		- Found that position bug and addressed it

#To-Do
Jared - Merging files to master (cleaning up unused files and insuring that he is not removing functionality)

Patrick - Undo commit and fix (pull requests in the future from now on)

		- Help Harry with GUI

Harry - GUI overlay

Alex and (Jared) - Transferring KIWIs

		- See pats flag

Ofek - World file

		- Add into project plan/general updates to project plan

		- Continue making variables configurable, entity count etc

Greg - Robot setup config

Haseeb - Moving around static element

		- Check if item is a robot

Carlo - Finishing off animal entities

		- Human and animal Models

##11/08/2015
#What we did this week
Patrick

 * Dynamic and static collision

Greg 
* General robot file
* Can create all robot types, but need to test carrier


Alex and Jared

* Finish off carrier supporting multiple pickers 

Ofek 

* Config file fixing
* Added drop off zone
* To build a test run script to run all test scripts with Greg

Carlo 

* Humans and animals
* Pretty much done - Moves in random directions
* Collision avoidance....
* Get incorporated by generation and GUI

Harry - Incorporate GUI
	
#To Do
Harry and Ofek

* To start writing up documentation and wiki and set up presentation for demo

Haseeb and Greg
 
* Focused on test framework

Patrick 

* Dynamic collision

Alex and Jared 
* Finish off carrier
* Start documentation