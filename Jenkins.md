Jenkins is very smart to install and configure.
My first experience was very good. I have done the follow steps and everything go well: 
 1. Install jenkins-1.530 for Windows (Windows 8) (Java Runtime SE required)
 2. Disable Windows Service "Jenkins", because it does not have sufficient rights to start UI-applications.
 3. Start: java -jar jenkins.war
 4. Install PlugIns MSBuild and EMail ext. and configure them
 5. Add new job: 
    Copy new assemblies, build C# solution, copy .exe to the deployment directory finally run the application

