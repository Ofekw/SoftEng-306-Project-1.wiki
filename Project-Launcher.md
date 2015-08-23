## Launch File
The project can be started by executing run.py. The launcher will call all the required functions like generateEntity, generateWorld, roscore and ros_stage automatically. 

Arguments can be given to the launcher to launch in different modes like:
* -d for Debugger
* -t for Testing
* -w for Webservice

Eg: "./run.py -d" for debugging

### Debugging
This mode will enable debugging during runtime

### Testing 
This mode will generate the required files like the world and entities but will not start the world and the gui

### Webservice
This mode will launch the project normally and starts the webservice feature
