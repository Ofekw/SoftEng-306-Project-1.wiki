#Remote status of entities

The webservice allows users to view the status of entities running in the simulation (or in the real world) remotely. The information displayed is similar to the "Mission Control" GUI that is launched alongside ROS. To start the webservice, start the simulation with the `./run.py -w ` command. Once all the services have loaded, you can view the remote data at: [htttp://ofek.io/ros](htttp://ofek.io/ros)

The webservice works by sending a JSON object to a server. This JSON object is parsed and loaded into a DataTable every second.