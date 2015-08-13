#Humans

Humans are dynamic entities that inherit from the Entity class. They make use of basic Entity features like subscribing and publishing to stage topics, movement functions, and the action stack.

There will be two types of humans; Visitors and Workers, though only Workers are implemented right now. Both Visitors and Workers are child classes of the Human class. Currently the Human class does not have any unique implementations in the class, though once the Worker class is designed, both the Visitor and Worker will inherit attributes from the Human.

##Visitor

The possible behaviour of a Visitor is not well defined, as we will not know their intentions, and they may possibly be impaired. Thus the current behaviour of the Visitor is to navigate around the orchard randomly.

The random navigation of the visitor is determined by two functions; go_to_rand_location() and random_nav().

###go_to_rand_location()

This function works by first generating a random x coordinate between -40 and 40, and a random y coordinate between -40 and 40.

Visitor will then append three goto_yx(coordX, coordY) functions to the action stack. The first action that should be performed is a goto movement that moves the Visitor vertically towards a y coordinate of -15; goto_yx(currentX, -15). This is done to place the Visitor in an area without any orchard rows. The next action is then moving the visitor horizontally towards the randomly generated x coordinate; goto_yx(randX, -15). Finally the visitor will move towards the random coordinate; goto_yx(randX, randY).

###random_nav()

This random navigation is very simple. It just randomly chooses a cardinal direction, turns to that direction, then moves forward between 15 to 30 metres.

##Collision Avoidance

The Visitor has a very basic level of collision avoidance. If an object is detected in front of it, it will stop movement, turn right, then move forward. It will always try to perform that set of actions whenever it detects a possible collision.