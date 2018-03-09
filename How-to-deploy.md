# How to Deploy on your localhost

In this section you will see **How to deploy INGInious on your localhost**.

## Install dependencies 
The app need the following dependencies: 
* [docker 1.13.0+](https://docs.docker.com/install/)
* [docker-compose 1.13.0+](https://docs.docker.com/compose/install/)
* [mongodb v3.2 or greater](https://docs.mongodb.com/manual/installation/)

## Download repository 
First of all, you need to clone the [Deployment repository](https://github.com/JuezUN/Deployment). 

After that, open **_deployment_configuration.env_** file and specify wisely the `JUDGE_HOME` variable value as this variable stores the route where you will have all the necessary repositories and files. 

Now open your console and the _run.sh_ file, this file will download, configure and run all the repositories on your localhost.

All ready? Now you can see the INGinius app running in [127.0.0.1:8080](http://localhost:8080), or If you changed the `INGINIOUS_PORT` variable in the _deployment_configuration.env_ file, the app will be running in 127.0.0.1:[INGINIOUS_PORT].


[Now you can go to how to configure](https://github.com/JuezUN/INGInious/wiki/How-to-configure)