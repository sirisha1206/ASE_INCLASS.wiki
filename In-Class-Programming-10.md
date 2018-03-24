# In Class Programming 10
Name:Naga Sirisha Sunkara

Class ID:40

Mail Id:nsbz5@mail.umkc.edu

Professor:Yug Yung Lee

The main purpose of this assignment is to deploy the application we created on heroku cloud.

Following are the steps to be followed to deploy the application on cloud.

1.Install heroku and create an account.Login to using the command 'heroku login'.

The following screenshot of command prompt while logging into heroku.

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP10/Documentation/loginheroku.PNG)

2.Initialize the application folder as git repository using command 'git init'.
![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP10/Documentation/git.PNG)

3.Make the changes in the package.json and add procfile to the application folder.

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP10/Documentation/procfile.PNG)

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP10/Documentation/serverjs.PNG)

4.Commit the code to the git repository with the command  git commit -am "icp".
![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP10/Documentation/gitcommit.PNG)

5.Create the heroku application with the command 'heroku create'.It creates an application in the heroku cloud.

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP10/Documentation/herokucreate.PNG)

6.Now push the created heroku application in to the cloud and open the application.

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP10/Documentation/herokudeploy.PNG)

7.Make sure the app is running by running the command 'heroku local web'

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP10/Documentation/apprunning.PNG)

8.we can access the application from anywhere using the created link.

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP10/Documentation/redirectingApp.PNG)

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP10/Documentation/homepage.PNG)



