Create the following two pointers in Robot.h:

       unique_ptr<Command> autonomousCommand;
       SendableChooser<Command*> chooser;

Do the following in Robot.cpp:

       // In RobotInit (after building subsystems!):

       // LeftAutoMode is default
       chooser.AddDefault("Left", new LeftAutoMode());
       chooser.AddObject("Centre", new CentreAutoMode());
       chooser.AddObject("Right", new RightAutoMode());
       SmartDashboard::PutData("Auto Modes:", &chooser);

       // In AutonomousInit:

       autonomousCommand.reset(chooser.GetSelected());
       if (autonomousCommand.get() != nullptr) {
              autonomousCommand->Start();
       }


