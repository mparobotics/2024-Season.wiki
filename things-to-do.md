—general things to do
1. Code reviews as people check in code
1. Design reviews to discuss the code logic, where code should go, if a new class is needed, what new functions should be added, etc
1. talk to each other about ideas for the code.
1. determine what sensors we want/need on the robot and discuss with the build team to get them put into CAD. These should not be an afterthought for the robot design
1. ~~design auto routes (no coding, just planning actions)~~

—testbed robot things

1. ~~Setup test robot (no drivebase, just electronics)~~
1. Control a motor - ~~basic percent control~~, ~~PID position control~~, PID velocity control — test prototypes for build team
1. ~~Read measurements from  pigeon IMU~~
1. ~~Detect a game piece with some kind of sensor. Learn how to code and wire several different types of sensors so we can have options. We want to know 1.f we have a note in our robot~~
1. ~~LEDs - useful for coding skills and debugging, possibly beginning of match alignment~~
1. ~~Display video from camera on computer~~
1. ~~Detect AprilTags~~ Measure relative position from apriltags, locate game pieces with google coral.

* now that we have a rough robot design we should be writing the testbed code to match the design. For example, we should know the arm angles for both intake position and amp shooting position. We should write the basic code to get to these angles then begin improving our speed to get to those positions. We might need to make a simple arm with a weight on it so we can tune the PID. 


—just drive base things
1. ~~Basic swerve drive code - clean up code from last year~~
1. ~~Swerve trajectory following - tune to be as fast and smooth as possible~~
1. Auto align to set position using limelight and apriltags, ~~auto aim at game piece~~
1.  Autonomous routines - ~~experiment with on-the-spot trajectory generation~~

—full robot things

1. Basic driver and helms control *Start as soon as we know what our design will be
* Intake on/off (from driver/controller)
* Shooter control (feeder and shooter)
* Arm control (intake to amp, amp to intake)
* Design LEDs with drive team ( what color when)
1. Any pid tuning necessary for mechanisms
1. Auto align and score in amp
1. Auto aim at speaker
1. Shoot from multiple locations
1. Auto align and climb on chain
1. Simple autos (1-2 note scoring)
1. Complex autos (3-4 notes?) (Center line notes?) (long distance shots?)(LEDs to assist with pre-match alignment) *FAST and RELIABLE
1. Fun LED patterns because they look cool (could indicate whether or not we have a note to aid with driver vision)
