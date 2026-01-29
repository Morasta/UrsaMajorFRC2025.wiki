* The locations for the modules must be relative to the center of the robot. Positive x values represent moving toward the front of the robot whereas positive y values represent moving toward the left of the robot.

* Kinematics is the conversion from Chassis speeds object and the swerve module objects.

* If we want a visual example of robot add this part here:
public class Example {
  private final StructArrayPublisher<SwerveModuleState> publisher;
  public Example() {
    // Start publishing an array of module states with the "/SwerveStates" key
    publisher = NetworkTableInstance.getDefault()
      .getStructArrayTopic("/SwerveStates", SwerveModuleState.struct).publish();
  }
  public void periodic() {
    // Periodically send a set of module states
    publisher.set(new SwerveModuleState[] {
      frontLeftState,
      frontRightState,
      backLeftState,
      backRightState
    });
  }

* The estimate of the robot's position on the field will drift over time.
* Mandatory arguments for creating odometry are:
   * Kinematics
   * Gyro angle
   * Initial position of each module
* IMU is the combination of the robot itself and the field. Basically allows the robot to move without running into anything. Uses gyro for where robot is.

* resetPosition uses 3 arguments. 
    * Current gyro angle
    * current module position
    * New field-relative Pose




https://docs.wpilib.org/en/stable/docs/software/kinematics-and-odometry/swerve-drive-kinematics.html 
