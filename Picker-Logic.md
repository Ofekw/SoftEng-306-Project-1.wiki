![](file:///home/patrick/Downloads/pickerLogic.png)

Above is a digram of how the picker robot navigates the world. It operates on the assumption that all states that the robot can be in are deterministic and that the robots only ever move at right angles. Implementation varies slightly due to the way ROS handles laser events, however the underlying logic is the same.