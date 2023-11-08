In general, you will need to have the ability to install software! We know that this is becomingly increasingly rare due to security restrictions.  

Our strategy for dealing with this is to encourage cogent3 users and developers to use isolated containers for their work.  This means that you can install whatever you want in your container, and it will not affect your host machine.  We will be using [Docker](https://www.docker.com) for this workshop.  You may still require help from your IT department to install the docker host on your machine, but once that is done, you will be able to install whatever you want in your container.

Docker is a container technology that is available for all major operating systems.  It is essentially a light weight version of linux isolated from your host OS.  We provide a docker configuration file that will build a container with all the software you need for the workshop.  

Docker workflow
---------------
```mermaid
graph LR
  subgraph t["`Configuration`"]
  a[install docker host]
  b[create DockerFile]
  c["`docker *build* -f DockerFile .`"]
  end
  subgraph u["`Use`"]
    d["`docker *run* image`"]
    e[browse container remotely]
    f[Edit code inside container]
    g["`docker *stop*`"]
    h(("docker --rm 
    (remove)"))
    i[(loads workspace from the host OS)]
    j[(writes workspace to the host OS)]
  end
  a-->b-->c
  t---->u
  i-->e
  i-->f
  e-->j
  f-->j
  d-->i
  j-->g
  g-->h
```












