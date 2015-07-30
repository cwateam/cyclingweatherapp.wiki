### Add new user if needed

Login as root.

Add user deployer `adduser deployer`

Add deployer to sudoers group `adduser deployer sudo`

### Add swap or physical main memory if needed

**Some server software installation steps needs at least 1 GB main memory.**

**Running application needs at least 4 GB main memory.**

Check total main memory avail `free` (as root)

If total is under 4 GB please add some swap or physical main memory.

#### Adding swap

[source](http://www.cyberciti.biz/faq/linux-add-a-swap-file-howto/)

Login as root.

Create storage file (1024 * 3584MB = 3670016 block size) `dd if=/dev/zero of=/swapfile1 bs=1024 count=3670016`

Secure swap file `chown root:root /swapfile1` and `chmod 0600 /swapfile1`

Set up a Linux swap area `mkswap /swapfile1`

Enable the swap file `swapon /swapfile1`

Update /etc/fstab file to activate /swapfile1 after Linux system reboot by adding `/swapfile1 none swap sw 0 0` to /etc/fstab file

Verify with `free`-command

### Install RVM, Ruby and Rails (single-user install for deployer)

[source](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-on-an-debian-7-0-wheezy-vps-using-rvm)

Login as deployer.

Make sure repositories are up-to-date `sudo apt-get update`

RVM will be installed from the project's website.

*Make sure you are doing this as deployer, not as root.*

Install RVM, Ruby, and Rails in a single command `\curl -L https://get.rvm.io | bash -s stable --rails`

One liner will not work at first. Read messages carefully and maybe run command *like* `gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3`

Then run `\curl -L https://get.rvm.io | bash -s stable --rails` again.

Will take awhile..

Make your environment aware of the new RVM installation `source ~/.rvm/scripts/rvm`

### Install Passenger and Nginx

Login as deployer.

Follow instructions on (only part 2.3) [https://www.phusionpassenger.com/documentation/Users%20guide%20Nginx.html#install_on_debian_ubuntu](https://www.phusionpassenger.com/documentation/Users%20guide%20Nginx.html#install_on_debian_ubuntu)

Open source version is fine.

To set Nginx (with Passenger) to automatically start at boot, run `sudo update-rc.d nginx defaults`

### Install Redis

[source 1](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-redis), [source 2](http://redis.io/download)

Login as deployer.

`sudo apt-get update`

`sudo apt-get install build-essential`

`sudo apt-get install tcl8.5`

`wget http://download.redis.io/releases/redis-3.0.2.tar.gz`

`tar xzf redis-3.0.2.tar.gz`

`cd redis-3.0.2`

`make`

`make test`

`sudo make install`

`cd utils`

`sudo ./install_server.sh`

enter, enter, enter, enter...

Now you can start and stop redis with commands `sudo service redis_6379 start` and `sudo service redis_6379 stop`.

To set Redis to automatically start at boot, run `sudo update-rc.d redis_6379 defaults`

### Secure Redis

Check firewall settings for Redis security. Application uses Redis only for scheduling jobs, but anyway it could be good idea to block incoming tcp-connections to port 6379 somehow.

If iptables default policy is allow then command (as sudo or root) `iptables -A INPUT -p tcp --dport 6379 -j DROP` could be vital.

Read [https://redisscan.shadowserver.org/](https://redisscan.shadowserver.org/) for more info about how important it is to block tcp/6379 (or some other port for Redis).

### Install Gdal

`sudo apt-get install gdal-bin`

### Configure Nginx for application deployment

`sudo nano /etc/nginx/nginx.conf`

Replace all with [this](https://github.com/cwateam/cyclingweatherapp/wiki/Nginx-configuration-example). It's a good starting point. Please notice that ruby version in line `passenger_ruby /home/deployer/.rvm/gems/ruby-2.2.1/wrappers/ruby;` could be wrong. Easy way to check this out is to give commands `cd /home/deployer/.rvm/gems/` and `ls -a`.

**Remember to** `sudo service nginx restart`

Configuration documentation from [here](https://www.phusionpassenger.com/documentation/Users%20guide%20Nginx.html#_configuring_phusion_passenger) and [here](http://wiki.nginx.org/Configuration)

### Node.js and Bower
```shell
# Download Node.Js package
wget https://nodejs.org/dist/v0.12.5/node-v0.12.5.tar.gz

#Extract files
tar -xzvf node-v0.12.5.tar.gz

cd node-v0.12.5

# In your extracted node-vX.YY.ZZ directory  
./configure
# The following will take some time
make  
sudo make install  
# To check installation succeeded
node --version
# Install bower
sudo npm install -g bower  
```

### Enable ssh agent forwarding and add public key for deployments

Add line `AllowAgentForwarding yes` to /etc/ssh/sshd_config. Good location would be in Authentication-section.

Add a public key from travis deployment ssh key pair to `home/deployer/.ssh/authorized_keys`.

The public key could be obtained from `config/deploy_id_rsa_enc_travis` with commands `openssl aes-256-cbc -k "encryption-password" -in config/deploy_id_rsa_enc_travis -d -a -out config/deploy_id_rsa` and `ssh-keygen -y -f config/deploy_id_rsa > config/deploy_id_rsa.pub`. Take a look: [Deployment instructions: Adding new private ssh key for auto deploys](https://github.com/cwateam/cyclingweatherapp/wiki/Deployment-instructions#adding-new-private-ssh-key-for-auto-deploys)