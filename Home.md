Welcome to the RoseBookBuySell wiki!
# Getting the backend up and running

### Things you will need to install
* homebrew
* Apple GCC
* mysql 2
* rails 3

## Installing homebrew:
    follow these steps: https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Installation.md#installation

## Install Apple GCC 4.2:
    $ brew install apple-gcc42

## Install RVM with Ruby:
    $ \curl -L https://get.rvm.io | bash -s stable --ruby

## Install MySQL:
    $ brew install mysql
    $ export PATH=$PATH:$(brew --prefix mysql)/bin

## Start MySQL:
    $ mysql.server start

## Running the backend:

* download or clone the repo and make sure you're in its directory
* make sure MySQL is running
* run the following commands:
    1. `$ rake db:create`
    2. `$ rake db:migrate`
    3. `$ rails s`
* the server should now be running at localhost:3000
* to view the available routes type the following command:
     `$ rake routes`