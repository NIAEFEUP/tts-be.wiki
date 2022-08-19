Welcome to the backend of the [time table selector](https://ni.fe.up.pt/tts/planner)!

# What is the TTS?

The TTS, or Time Table Selector, is a platform developed by [NIAEFEUP](https://ni.fe.up.pt/) to help students from UPorto University to build their 
subject schedules for the next year. 

One might think that this is a little bit unuseful. I mean, we don't need a full program to do this, right? Yah, but
you also don't need a website to schedule a meeting between friends like Doodle, but it eases life and we can solve our problems in an organized and fancy way :sparkles:!  


This backend is mainly responsible for **cleaning** the databases and providing the **API** to the [frontend](https://github.com/NIAEFEUP/tts-revamp-fe). 


# Installation 
## Prerequisites
- `docker`
- `docker-compose` 

## Installing docker 
To install docker, take a look on the [official website](https://www.docker.com/) and follow the [`Get docker`](https://docs.docker.com/get-docker/) section to install it. If you're using windows, make sure to have the [`wsl`](https://docs.microsoft.com/en-us/windows/wsl/install) installed.   

In case you're using linux, after installing docker check the [`Manage Docker as a non-root user`](https://docs.docker.com/engine/install/linux-postinstall/), so you can use docker without the `sudo` command.  


# Usage 

```bash 
sudo bash ./scripts/exec.sh     # Linux
./scripts/exec.ps1              # Windows 
```

Pretty easy, isn't it? 😊 


