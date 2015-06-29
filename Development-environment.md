# Development environment

**UNDER CONSTRUCTION**

The backend of the project is made with Ruby on Rails, with AngularJS in the front. In addition, you will need git for revision control.  

Required technologies therefore include  
* git
* Ruby
* Rails
* Node.js
* Bower

## Installation instructions (Linux)

The following instructions have been tested on a fresh Ubuntu 14.04 installation (June 2015), on a computer with administrator privileges. These instructions rely and expand on those specified in the University of Helsinki CS department courses [Server-side web programming with Ruby on Rails](https://github.com/mluukkai/WebPalvelinohjelmointi2015/wiki/railsin-asennus) and [Browser-side web programming](http://web-selainohjelmointi.github.io/#14.3-Testien-suorittaminen) (both in Finnish).  

### Prerequisites  
Run the following in a terminal (requires root privileges).  
```shell  
# Install some prerequisites  
sudo apt-get install g++ npm git libffi-dev zlib1g-dev openssl libssl-dev libsqlite3-dev  
# Not all of the following may be strictly necessary, so you may attempt installation without these, and install them in case of failure  
# autoconf bison libyaml-dev libreadline6-dev libncurses5-dev libgdbm3 libgdbm-dev  
```

### Node.js and Bower
These should be installed first as some of the gems in the project rely on these.  
Fetch the install package from the [Node.js website](https://nodejs.org/). Extract it, navigate to the extracted directory in a terminal and run the following (tested with node-v0.12.5):
```shell  
# In your extracted node-vX.YY.ZZ directory  
./configure  
# Note: the following will take some time
make  
sudo make install  
# Check installation succeeded
node --version
# Install bower (this will also take some time)
sudo npm install -g bower  
```

### Git, Rails and Ruby

Copying and pasting the following in a terminal will install [Ruby](https://www.ruby-lang.org/en/) and [Rails](http://rubyonrails.org/) using [Rbenv](https://github.com/sstephenson/rbenv).  

```shell
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv  
echo 'export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"' >> ~/.bash_profile  
echo 'export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"' >> ~/.bashrc  
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile  
echo 'eval "$(rbenv init -)"' >> ~/.bashrc  
source ~/.bashrc  
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build  
# If the process hangs or fails at the following, open a new terminal and try again  
# If all else fails, restart your computer and try again  
rbenv install 2.2.0  
rbenv global 2.2.0  

echo 'gem: --no-ri --no-rdoc' >> ~/.gemrc  

# The following are best executed one by one, as they may require the user to separately accept some actions  
gem install rdoc  
gem install bundler  
gem install rake  
rbenv rehash  
gem install rails  
rbenv rehash  
```

## Project directory setup
Clone the project repository, navigate to the cwa directory and run ```bundle install```. Then run the required migrations with ```rake db:migrate RAILS_ENV=development```. If you wish to user the provided Thingsee device profile, you may seed your database with ```rake db:seed```.  
Finally, install the required Bower dependencies with ```rake bower:install```.  

You may try out the app by running ```rails s``` in the terminal and navigating to ```localhost:3000``` in your browser.  

In order to set up your own server, you will need an ```application.yml``` file in the config directory, containing the necessary environment variables; see the file ```config/application.example.yml``` for a template.  
