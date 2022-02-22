# Introduction
In case you encounter a wiped staging server, for one reason or another, it's important to know how to recreate it in an as efficient way as possible. This requires following scripts and directories exactly, as many of the pre-created service files etc. rely on specific details. You will need access to the actual server, as well as the staging nginx server which normally serves `cress-staging.simssa.ca` -- this would be the upstream nginx.

# The Server Setup
At the time of this writing (February 2022), the newest version of cress-staging was just successfully deployed. We used Ubuntu 18.04.6 LTS as the VM image, but I believe Ubuntu 20.4 should also work. So the first task is creating a new instance with one of these images. 

Once you've SSH'd into the server, get sudo access and run `apt-get update && apt-get dist-upgrade` to get the latest version of the package list and the packages themselves. 

Once that is done, create `/srv/cress/` and `cd` into it. Then, run `git clone https://github.com/DDMAL/mei-mapping-tool.git`. 

Once the `mei-mapping-tool` directory is cloned, rename it with `mv mei-mapping-tool mei-mapping-tool-dev`. This is the directory in the scripts, but you're also welcome to change the scripts instead. 

You will now need to install Node.js and MongoDB. Run `apt install nodejs` to get Node, then `apt install npm` to get the Node Package Manager.