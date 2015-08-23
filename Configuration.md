#Configuration

Most entities and simulation based variables can be configured.

In the root directory there is a `config.properties` file. Edit this text file to control how many pickers, carriers, animals, obstacles, humans, robot capacities and the amount of orchards are spawned. At the moment there is a limit of 5 per entity due to ROS stage hardware limitations.

The information in this file is processed by the run script and piped to each dependent generation script. 