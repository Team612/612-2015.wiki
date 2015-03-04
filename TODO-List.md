### Week 5 Robot (due 2/8/2015)
Programming efforts:
* [ ] Populate `OI.cpp` with `Joystick` and `JoystickButton` objects (partially complete)
* [ ] Try out LiveWindow
* [ ] Try out NetworkTables
* [ ] Investigate `PIDController`, `PIDCommand`, and `PIDSubsystem` classes for the elevator
* [ ] Doxygen formatted comments (see [guidance](http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html)).
* [ ] Command sequence to drive towards a tote, grab it, and lift.
* [ ] Vision processing aligns the robot to a tote

### Week 4 Robot (due 2/1/2015)
Discuss with drive team:
* [ ] Define best-guess joystick button mapping

Programming efforts:
* [ ] Vision processing causes the robot to move (Implement a `Command` that does so) [#92](https://github.com/Chantilly612Code/612-2015/issues/92)
* [ ] Implement a `CommandGroup` [#93](https://github.com/Chantilly612Code/612-2015/issues/93)
* [ ] Implement a second autonomous mode [#94](https://github.com/Chantilly612Code/612-2015/issues/94)
* [ ] Create at least 4 unit tests for the robot
* [ ] Datalogging with additional sensors
* [ ] Investigate using the LiveWindow on the driver station dashboard
* [ ] Refine Mecanum drive (perhaps sensors can help)
* [x] PDB information could be used to disable non-critical robot features if necessary (implemented)

### Week 3 Robot (due 1/25/2015)
Programming efforts:
* [x] Subsystems to add and implement:
    * [x] Elevator --- See issue #54 and implement
    * [x] Latch --- See issue #54 and implement
    * [x] PDB for Power Distribution Board
    * [x] MecanumDrivetrain implementation
    * [x] Forks ? To go with created ForksOut/ForksIn commands 
* [x] Commands to add and implement:
    * [x] ElevatorRaise
    * [x] ElevatorLower
    * [x] LatchOpen
    * [x] LatchClose
* [x] Joystick OI interface
* [x] Add code to `CommandBase.cpp` for each subsystem
* [x] Vision algorithm exploration with several images of the totes
* [ ] Datalogging of Joystick and motor values (we're printing it out but not datalogging)
* [x] Deploy code to the RobotRIO.  Demonstrate it runs on reboot.
* [x] 2 programmed Elevator positions to carry totes (changed via button push)
* [x] Add sensors to appropriate subsystems
* [x] Investigate using LEDs on the robot as feedback to the driver
* [x] Get the camera working on the robot (viewable on the Driver station laptop)
* [x] Update `gh-pages` branch with latest documentation
* [x] Test Mecanum drive
* [x] Configure the router 

### Week 2 Robot (due 1/18/2015)
**DONE**
This milestone should have a robot with:
* [x] Correctly set up Eclipse and git for every team member in linux and windows
* [x] Correctly set up Driver Station laptop & several team members with backup driver stations

Programming efforts:
* [x] a Drive Train (simple Arcade drive will suffice)
* [x] a simple Autonomous to drive forward for 4 seconds and stop.  Implemented as a Command AutonomousSimple (has programming errors to resolve)
* [x] Subsystems
    * [x] DriveTrain
* [x] Commands
    * [x] Drive
    * [x] AutonomousSimple
