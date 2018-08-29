The program flow is rather simple.  There is a flowchart down below.
1. When the robot first turns on, the Rio attempts to find the Robot class defined in the build.gradle file:

`def ROBOT_CLASS = "frc.team6443.robot.Robot"`
Inside that class is a method called roboInit()* is called.  It is called once during the lifetime of the robot.

2. Whenever you enable teleop or autonomous, teleopInit() and autonomousInit() are called respectively (once).

*The start of the robot begins in RobotBase (your Robot.java class extends this) at the main() method.  Your robot is created and the startCompetition() method is called.  The IterativeRobotBase class (which your TimedRobot base extends, therefore RobotBase) has roboInit() inside its startCompetition().