This document is about how to replicate the development environment for this project

### SDKs & Tools
* Install .NET SDK Version 8 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through packages in your Linux distro
* Install Git from the official page Git [GIT](https://git-scm.com/) or through packages in your Linux distro

### Clone the repository in your local
* Run the following command to clone it in your local environment
git clone 
     * `https://github.com/mcrisler/CS690-FinalProject-PartyList.git`

### Testing
* Change the directory to the solution folder
     * `cd PartyListProject.1`
* Run the test command
     * `dotnet test` - If the tests pass, you have successfully set up the development environment
     * A successful test should look like this:
     * ![image](https://github.com/user-attachments/assets/79b87ac2-3c45-41b7-81cc-f4f1b357e375)


### Running
* Go inside the project directory
     * `cd PartyListProject.1` -  Change directory into the solution
     * `cd PartyList` - Change directory into the project
     * `dotnet run`
     * You should then see the main menu of the application:
     ![firstproj](https://github.com/user-attachments/assets/777ccf1b-e5fb-47eb-8cc6-6d62ecf485a6)


### Development
The repository is protected, so you can not directly commit to the main branch. Please follow these steps to contribute to the project:

* Create a branch
* Do your changes
* Test locally and make sure they pass
* Commit/push your branch
* Create a pull request

### Making a release
* Inside the solution directory
     * `dotnet publish`
     * Copy/paste the `party-list-data.txt` file to the publish folder noted in the output of the command
     * `zip -r PartyListProject.zip *` to create the zip file of the executables
* Create a new release in GitHub with the appropriate version number and notes