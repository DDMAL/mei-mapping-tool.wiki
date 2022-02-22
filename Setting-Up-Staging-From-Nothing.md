# Introduction
In case you encounter a wiped staging server, for one reason or another, it's important to know how to recreate it in an as efficient way as possible. This requires following scripts and directories exactly, as many of the pre-created service files etc. rely on specific details. You will need access to the actual server, as well as the staging nginx server which normally serves `cress-staging.simssa.ca` -- this would be the upstream nginx.

# The Server Setup
At the time of this writing (February 2022), the newest version of cress-staging was just successfully deployed. We used Ubuntu 18.04.6 LTS as the VM image, but I believe Ubuntu 20.4 should also work. So the first task is creating a new instance with one of these images. 

Once you've SSH'd into the server, get sudo access and run `apt-get update && apt-get dist-upgrade` to get the latest version of the package list and the packages themselves. 

Once that is done, create `/srv/cress/` and `cd` into it. Then, run `git clone https://github.com/DDMAL/mei-mapping-tool.git`. 

Once the `mei-mapping-tool` directory is cloned, rename it with `mv mei-mapping-tool mei-mapping-tool-dev`. This is the directory in the scripts, but you're also welcome to change the scripts instead. 

You will now need to install Node.js and MongoDB. Run `apt install nodejs` to get Node, then `apt install npm` to get the Node Package Manager. In order to get all of the dependencies to work, you may need to work with a specific version of Node. At the time of writing, Node `v14.17.0` and npm `6.14.13` were used. To change the version, you can use _n_, a Node version manager, with `npm install -g n`.

# Node and MongoDB Setup
Once you're in the cloned Cress repository, and with the correct Node and npm versions installed, you will need to execute a couple more commands for Cress to run on the server. Start with `npm install mongoose` to get Mongoose.

Then, run `npm install` to get the dependencies. This is the step that may prove most difficult. Make sure you're running it in sudo if you get access errors. Furthermore, if the command keeps failing, you may have to debug based on the messages. Unfortunately, there is no one single fix for getting this step to work. Deleting `package.json` and running `npm install` again is one possible solution amongst many others.

After successfully completing the Node setup, you will now need to get [MongoDB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) onto the server. Up-to-date instructions will be on this page, but what we did was:

* `wget -qO - https://www.mongodb.org/static/pgp/server-5.0.asc | sudo apt-key add -`

* `echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/5.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list`

* `sudo apt-get update`

* `sudo apt-get install -y mongodb-org`

If all of these steps were successful, you should have a correctly configured MongoDB instance on the server. To test it, run `systemctl start mongod.service` to start the database. If the status reads `active (running)`, you should be good. Here is the exact `mongod.service` file that was present at `/lib/systemd/system/mongod.service` for debugging purposes:

```
[Unit]
Description=MongoDB Database Server
Documentation=https://docs.mongodb.org/manual
After=network-online.target
Wants=network-online.target

[Service]
User=mongodb
Group=mongodb
EnvironmentFile=-/etc/default/mongod
ExecStart=/usr/bin/mongod --config /etc/mongod.conf
PIDFile=/var/run/mongodb/mongod.pid
# file size
LimitFSIZE=infinity
# cpu time
LimitCPU=infinity
# virtual memory size
LimitAS=infinity
# open files
LimitNOFILE=64000
# processes/threads
LimitNPROC=64000
# locked memory
LimitMEMLOCK=infinity
# total threads (user+kernel)
TasksMax=infinity
TasksAccounting=false

# Recommended limits for mongod as specified in
# https://docs.mongodb.com/manual/reference/ulimit/#recommended-ulimit-settings

[Install]
WantedBy=multi-user.target
```