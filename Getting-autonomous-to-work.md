In robotContainer, In getAutonomousCommand, add return Commands.sequence(
return Commands.sequence (
New DriveForwardCmd(m_robotDrive, //distance:0).withTimeout(//seconds:2)
);
In DriveForwardCmd add
addRequirements(driveSubsystem);