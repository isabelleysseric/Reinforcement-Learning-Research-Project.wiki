<p align='center'>
  <a href="https://norlab.youtrack.cloud/issues?q=project:%20%7B%F0%9D%94%96%20SNOW-sim%7D">SSIM-Sim</a> (Youtrack)
  &nbsp; • &nbsp;<a href="https://norlab.ulaval.ca/research/snow/">SNOW</a> (Website)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Reinforcement-Learning-Research-Project">Reinforcement-Learning-Research-Project</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Reinforcement-Learning-Research-Project/wiki">Reinforcement-Learning-Research-Project</a> (Wiki)
  &nbsp; • &nbsp;<a href="https://hub.docker.com/u/isabelleysseric">isabelleysseric</a> (Docker)
  &nbsp; • &nbsp;<a href="https://app.gazebosim.org/isabelleeysseric">User: isabelleeysseric</a> (Fuel Ignition Gazebo)
  &nbsp; • &nbsp;<a href="https://app.gazebosim.org/search;q=NORLAB">Models: NORLAB</a> (Fuel Ignition Gazebo)
  &nbsp; • &nbsp;<a href="https://norlab.ulaval.ca/">NORLAB</a> (Laboratoire de recherche)
  &nbsp; • &nbsp;<a href="https://www.ulaval.ca/etudes/cours/glo-4001-introduction-a-la-robotique-mobile">GLO-4001-introduction-a-la-robotique-mobile</a> (Cours)<br/><br/>
  <a href="https://github.com/isabelleysseric">isabelleysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://isabelleysseric.com/">isabelleysseric.com</a> (Portfolio)
  &nbsp; • &nbsp;<a href="https://www.linkedin.com/in/isabelle-eysseric/">isabelle-eysseric</a> (LinkedIn) <br/>
</p>
<br/>
<br/>


<p align="center">
  <img src="https://github.com/isabelleysseric/Reinforcement-Learning-Research-Project/blob/master/norlab_logo_noir.PNG?raw=true" />
</p>  
<br/>
<br/>


## Introduction

Hello, this wiki is for the internship I did at [NORLAB](https://norlab.ulaval.ca/), Nordic Robotics laboratory, during the winter of 2022 for [SNOW](https://norlab.ulaval.ca/research/snow/) project and more specifically for the SNOW-Sim project.  

My mandate was to find among the simulators on the market, the best simulator for autonomous vehicles in winter and off-road conditions.  

All simulators corresponding to our domain have been searched.  

Among those who had all the requirements, only 3 were selected (Ignition, AGX Dynamics & Omniverse) and only 2 tested (Ignition, AGX Dynamics).  

At the end of the tests, only Gazebo Ignition (Fortress Version) met our expectations. It is therefore this one that has been deployed and for which you will be able to find the installation files, modeling files and its Docker images.  

<br/>

<p align="center">
  <img src="https://knoef.info/wp-content/uploads/2020/06/SnowRunner_20200430003708_.gif" alt="SnowRunner with Havok" />  
</p>
<p align="center">
  Figure: SnowRunner game with Havok physics engine  
</p> 

<br/>
<br/>

**Mandate**: Find, test and deploy a simulator for development, training & validation.  

<br/>
<br/>

*Stages*:

* *Stage 0*: Setup environment & RL 1
* *Stage 1*: Research and analysis & RL 2
* *Stage 2*: Research and analysis & RL 3
* *Stage 3*: Testing & RL 4 
* *Stage 4*: Deployment & Documentation

<br/>
<br/>

## Definition

<br/>

**Problem**:  
* Off-road environment in the subartic region  
* Complex / Uncertain environment  
* Extreme climate: winds, flurries, blizzard, ...

<br/>

**Requierments**:  

* *Hardware requirements*:  
    * Linux  
    * ROS  
    * Sensors output
    * Headless mode  

* *Reliability of physics engines*:  
    * Mobile robotics
    * Real time  

* *Software*:  
    * Maintenance
    * Support community  

<br/>

**Analyzed Physics**:  
* *Base of physics*: Kinematic, System dynamics, Particle & Fluid dynamics
* *Body physics*: Rigid, Multi & Soft Body
* *Vehicle physics**: Drivetrain, Braking, Suspension, Sterring, Tires, Mass distribution & Aerodynamics 
* *Physics for modeling*: Particle & Fluid dynamics, Soft Body  

<br/>  
<br/>

<p align="center">
  <img src="https://s.yimg.com/ny/api/res/1.2/IG0ahfk5ehcpx6CKVU46UQ--/YXBwaWQ9aGlnaGxhbmRlcjt3PTk2MDtjZj13ZWJw/https://media-mbst-pub-ue1.s3.amazonaws.com/creatr-uploaded-images/2020-10/59a617c0-1418-11eb-affb-afcb51285261" />  
</p>
<p align="center">
  Figure: Off-Road with Unreal physics engine  
</p> 

<br/>
<br/>

## Candidate simulators

* [Gazebo Ignition](https://ignitionrobotics.org/docs/fortress) (Open Robotics)
* [AGX Dynamics](https://www.algoryx.se/documentation/complete/agx/tags/latest/UserManual/source/index.html) & []()AGX Unity
* [Omniverse](https://developer.nvidia.com/nvidia-omniverse-platform)(Nvidia)
* [CARLA](https://carla.readthedocs.io/en/latest/)
* [SVL](https://www.svlsimulator.com/)(LG) -> Discontinued
* [CoppeliaSlim](https://www.coppeliarobotics.com/helpFiles/)(V-REP)
* [BeamNG](https://documentation.beamng.com/)
* [Havok](https://www.havok.com/) (Games Dynamics SDK)
* [AirSim](https://airsim-fork.readthedocs.io/en/docs/) (Microsoft)
* [Chrono Project](https://api.projectchrono.org/) (Google)
* [Applied Intuition](https://www.appliedintuition.com/)

<br/>
<br/>

## Github repositories

* [Reinforcement Learning](https://github.com/isabelleysseric/Reinforcement-Learning-Research-Project/wiki/Reinforcement-Learning) 
* [Simulator](https://github.com/isabelleysseric/Reinforcement-Learning-Research-Project/tree/master/Simulators)  
* [Modeling](https://github.com/isabelleysseric/Reinforcement-Learning-Research-Project/tree/master/Modeling)  
* [Docker](https://github.com/isabelleysseric/Reinforcement-Learning-Research-Project/tree/master/Docker)  
* [Report](https://github.com/isabelleysseric/Reinforcement-Learning-Research-Project/tree/master/Report)  
<br/>
<br/>

