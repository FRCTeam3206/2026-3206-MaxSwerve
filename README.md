# Team 3206 2026 MaxSwerve Drivebase

MAXSwerve drivebase code for Team 3206. The code is based on the [REVrobotics MAXSwerve Java Template v 2026.0](https://github.com/REVrobotics/MAXSwerve-Java-Template) modified with features that our team uses.

## Features
* Code from RobotContainer is moved to Robot to create a simpler code structure.
* Logging is enabled via DataLog and Epilogue.
* Spotless has been added for consitent code formatting.
    * Run `./gradlew spotlessApply` at the top level of the code repository to format code.
* GitHub CI Workflows have been added for verifying that the code builds and that it is properly formatted.
* Uses a NavX 2 gyro.
* Includes non-physics based simulation support.
* Includes [PhotonVision](https://docs.photonvision.org/en/latest/index.html)-based vision (with sim) for field localization