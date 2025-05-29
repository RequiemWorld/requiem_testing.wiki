The information existing out there right now is in-actionable at the scale we are starting out at. The following is the pragmatism being applied to get started:

- The system be restarted for every test case.
- The system can be tested locally by using testcontainers for the infrastructure.
- The test cases are responsible for starting the system under test and any dependencies (even if only once)
- The test cases are told how to start the application, with a command to start with.
- The test cases will have to tell to give a port to the application to use so that multiple instances can be ran at once. 