### Working with the Cogent3 Workshop 2023 isolated environment

1. Open VS Code
2. Select "Open Folder" from the File menu
3. Navigate to the Cogent3_Workshop_2023 folder and select it
4. Select "Open" to open the folder
5. Select "Reopen in Container" when prompted, or from the Remote Explorer menu (the icon at the bottom left of the VS Code window that looks like **≶**)
6. VS Code will now build the container and install cogent3 and all of its dependencies.  This may take a few minutes (from 1 to 10 in our experience across a variety of laptops).  It should only be required the first time you open the container in VS Code.
7. When the container is ready, you will see a terminal window open in VS Code.  The terminal prompt should identify that you are in the (C3) virtual environment
8. You can now open the sample notebook by selecting it from the file explorer on the left of the VS Code window.  You can also create a new notebook by selecting "New Notebook" from the File menu.
9. Note that the sample notebook includes a cell that imports cogent3, and prints out it's version.  If you can run that cell without error, then you have successfully configured your environment and are ready for the workshop.
![[container_notebook.jpg]]

## Sending a file to your container

Once inside the Docker container, you will be in the `/workspace` directory.  This is a bind mount to the `Cogent3_Workshop_2023` directory on your host machine.  Any files you create or edit in this directory will be available on your host machine, and vice versa.

So to copy files to your container to work with (data, python scripts, or jupyter notebooks), simply copy them to the `Cogent3_Workshop_2023` directory on your host OS and they will appear in the container.