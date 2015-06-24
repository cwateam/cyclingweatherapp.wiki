# Development environment

The backend of the project is made with Ruby on Rails, with AngularJS in the front. In addition, you will need git for revision control.  

Required technologies include 
* git
* Ruby
* Rails
* Node.js
* Bower

## Installation instructions (Linux)

The following instructions have been tested on a fresh Ubuntu 14.04 installation. 

### Git, Rails and Ruby

Copying and pasting the following in a terminal will install [Ruby](https://www.ruby-lang.org/en/) and [Rails](http://rubyonrails.org/) using [Rbenv](https://github.com/sstephenson/rbenv). 

```shell
sudo apt-get install git libffi-dev zlib1g-dev openssl libssl-dev  
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv  
echo 'export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"' >> ~/.bash_profile  
echo 'export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"' >> ~/.bashrc  
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile  
echo 'eval "$(rbenv init -)"' >> ~/.bashrc  
source ~/.bashrc  
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build  
# If the process hangs or fails at the following, open a new terminal and try again  
# If it still fails, try the following command (uncomment and paste in terminal)
# sudo apt-get install autoconf bison libyaml-dev libreadline6-dev libncurses5-dev libgdbm3 libgdbm-dev  
# If all else fails, restart your computer and try again  
rbenv install 2.2.0  
rbenv global 2.2.0  

echo 'gem: --no-ri --no-rdoc' >> ~/.gemrc  
gem install rdoc  
gem install bundler  
gem install rake  
rbenv rehash  
gem install rails  
rbenv rehash  
```