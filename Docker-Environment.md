Use the docker environment for development.  If a feature or piece of code works in the sling docker container, then it will work on the server.  This is not otherwise the case with MAMP.

#Requirements
* Get docker (https://www.docker.com/)
* Get kitematic (https://kitematic.com/)

#Setup
1. Clone the slingapp repo to wherever or use your existing local repo.  
2. Open a command prompt and navigate to the repo base directory ( the one with the README.md file )
3. Run `docker build -t sling-image .` The dot is the location of the Dockerfile.
   Docker will build the image and return to the prompt when finished.
4. Run `docker run -itp 80:80 -p 443:443 --name sling sling-image`
5. Open Kitematic and click on the sling container running on the left.  
6. Click on 'Settings' then 'Volumes'.
7. Change the volume to the base sling repo directory.


#Other Commands
`docker attach sling` - Attaches to the container if you disconnect.

`docker stop sling` - Stops the sling container.

`docker rm sling` - Deletes the running sling container.  Useful if you want to rebuild it.

`docker build -t sling-image .' - Builds an image from a Dockerfile in the current directory and names it sling-image.

 