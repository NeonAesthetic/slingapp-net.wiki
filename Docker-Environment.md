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


#Other Commands<br>
`docker attach sling` - Attaches to the container if you disconnect.

`docker stop sling` - Stops the sling container.

`docker rm sling` - Deletes the running sling container.  Useful if you want to rebuild it.

`docker build -t sling-image .` - Builds an image from a Dockerfile in the current directory and names it sling-image.

#Scripts<br>
To make debugging the socket server easier, here's a guide on creating a script in the container that will restart the
socket server and display the php_errors.log in kitematic. Every time a change is made in the socket server, run the script and the changes will take effect.

**Windows Refresh Script Guide**

1. Open Powershell and type `docker attach sling`
2. Install Vim by typing this in powershell: `get-apt update; get-apt install vim`
3. Goto the home directory ~/ and create a folder called scripts
4. create file called "refresh" using vim
   command: `vim refresh`

paste the following script:

----------------------------------------------------
#!/bin/bash

cd /var/www/sling; php manage.php websocket restart<br>
cd /var/www; tail -f php_errors.log

----------------------------------------------------

5. open the bashrc file using "vim ~/.bashrc"
6. paste this line at the end of the file "export PATH=$PATH:~/scripts"
7. Save and close .bashrc
8. type "exec bash" in the terminal to restart bash

Now all you have to do is type `refresh` anywhere within the container and it will
restart the socket server and display the php_error.log

Note: to display errors in the php_error.log use the function `error_log(my_error_string)` in php.
 