# Docker command to pull and run Salome-Platform 
```bash
$ docker pull trophime/salome-7.8.0
$ docker run -ti -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix -v $HOME/.Xauthority:/home/feelpp/.Xauthority --net=host --pid=host --ipc=host --env QT_X11_NO_MITSHM=1 trophime/salome-7.8.0:nvidia
```