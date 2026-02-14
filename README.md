task: Launch Jenkins and explore projects and users

steps_completed:
  - Launched EC2 instance on AWS
  - Configured security group to allow ports 22 and 8080
  - Connected to EC2 using SSH
  - Installed Java 17 
  - Installed Jenkins on Amazon Linux
  - Started and enabled Jenkins service
  - Accessed Jenkins via public IP on port 8080
  - Completed initial Jenkins setup

jenkins_exploration:
  - Created a Freestyle project named demo-project
  - Added Execute Shell build step
  - Ran the build and verified console output
  - Successfully executed the build

user_management:
  - Enabled Jenkins own user database
  - Created new users
  - Explored basic user and node management


