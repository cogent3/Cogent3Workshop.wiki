## Connecting to a running container using VS Code 

1. Click the button in the bottom left corner of the VS Code window that says `><` and select `Remote-Containers: Attach to Running Container...` 
![Attach to running container](https://github.com/cogent3/Cogent3Workshop/assets/1835007/d41fa260-14ef-4186-bd85-5c32c09cbafe)

1. Select the container you want to attach to from the list of running containers.
1. VS Code will open a new window with the container attached.  You can now edit files in the container using VS Code.

### Editing a jupyter notebook in the container

1. In the attached VS Code instance, you can either create a new Jupyter notebook by right-clicking in the Explorer, selecting New File, and giving it a .ipynb extension, or you can open an existing .ipynb file from the /workspace directory
![Editing a notebook in a container](https://github.com/cogent3/Cogent3Workshop/assets/1835007/99817029-8806-4d5b-a2bb-5cc7e668f7e5)
2. Note: your default directory will be the /workspace directory in the container, which will be mounted to the current director (when you ran the docker run command) in your host OS.  Any files you create in the container will persist between container sessions.
2. The Jupyter extension in VS Code provides an interactive interface similar to the classic Jupyter web interface. You can add cells, run code, visualize outputs, and more.

### using the ZSH shell in VS Code's terminal

ZSH is a more descriptive shell for working with the terminal.  To use it in VS Code, open a terminal in VS Code using the command ctrl-` and then type `zsh` and press enter.  You can then use the terminal as you normally would.

You can also choose a new ZSH shell in the terminal drop down.

You can also tell VS Code that you want to default to ZSH shells when you open a new terminal by clicking on the preferences cog icon, selecting settings and modifying the `Terminal > Integrated > Default Profile: Linux` setting to `zsh`.

![ZSH shell in VS Code](https://github.com/cogent3/Cogent3Workshop/assets/1835007/96d0dbce-bea0-4ba7-8f99-08b992167da8)
