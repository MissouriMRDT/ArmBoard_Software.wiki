These are the values passed between gripper and arm. The values are different from rovecomm's due to serial being much simpler when values are kept betweeen 0 and 255, and only the arm and gripper boards need to know these values

commands to gripper:

moveGripper = 1;
spinCap = 2;
powerEnable = 3;
powerDisable = 4;


Messages from gripper:
GripperOvercurrent = 5;

When transmitting multi byte data such as speed, least significant bits go first

Baud is 115200