
### Week 2 Robot (due 1/18/2015)
This milestone should have a robot with:
* [ ] Correctly set up Eclipse and git for every team member in linux and windows
* [ ] Correctly set up Driver Station laptop & several team members with backup driver stations

Programming efforts:
* [x] a Drive Train (simple Arcade drive will suffice)
* [x] a simple Autonomous to drive forward for 4 seconds and stop.  Implemented as a Command AutonomousSimple (has programming errors to resolve)
* [x] Subsystems
    * [x] DriveTrain
* [x] Commands
    * [x] Drive
    * [x] AutonomousSimple

### Week 3 Robot (due 1/25/2015)
Discuss with drive team:
* [ ] Define best-guess joystick button mapping

Programming efforts:
* [ ] Subsystems to add and implement:
    * [x] Elevator --- See issue #54 and implement
    * [x] Latch --- See issue #54 and implement
    * [ ] PDB for Power Distribution Board
    * [x] MecanumDrivetrain implementation
    * [x] Forks ? To go with created ForksOut/ForksIn commands 
* [ ] Commands to add and implement:
    * [ ] ElevatorRaise
    * [ ] ElevatorLower
    * [ ] LatchOpen
    * [ ] LatchClose
* [x] Joystick OI interface
* [ ] Add code to `CommandBase.cpp` for each subsystem
* [ ] Vision algorithm exploration with several images of the totes
* [ ] Datalogging of Joystick and motor values
* [x] Deploy code to the RobotRIO.  Demonstrate it runs on reboot.
* [ ] 2 programmed Elevator positions to carry totes (changed via button push)
* [ ] Add sensors to appropriate subsystems
* [ ] Investigate using LEDs on the robot as feedback to the driver
* [ ] Get the camera working on the robot (viewable on the Driver station laptop)
* [x] Update `gh-pages` branch with latest documentation
* [ ] Test Mecanum drive
* [ ] Configure the router
* [ ] 

### Week 4 Robot (due 2/1/2015)
Programming efforts:
* [ ] Create at least 4 unit tests for the robot
* [ ] Vision processing causes the robot to move
* [ ] Datalogging with additional sensors
* [ ] Refine joystick button mapping
* [ ] Refine Mecanum drive (perhaps sensors can help)
* [ ] Investigate using the LiveWindow on the driver station dashboard
* [ ] PDB information could be used to disable non-critical robot features if necessary

### Week 5 Robot (due 2/8/2015)
Programming efforts:
* [ ] Vision processing aligns the robot to a tote
* [ ] Command sequence to drive towards a tote, grab it, and lift. 
