NOTE THAT THESE INSTRUCTIONS MIGHT ONLY WORK WITH THE UBUNTU 12.04 LTS 64bit RELEASE

To run the project, you first need to make sure that you have erlang and R installed.

## Install Erlang:
Download erlang: 
http://packages.erlang-solutions.com/erlang/esl-erlang/FLAVOUR_1_general/esl-erlang_16.b.1~ubuntu~precise_amd64.deb

Install it:
sudo dpkg -i <deb file>

## Install R (and friends):
The backend system uses R for statistical computations, such as time series forecasting (a.k.a predictions). It can be used through calls to the API, and uses an internal interface to feed commands from Erlang to R and get back results. In order to compile the project, two of three parts are necessary, and in order to run time series forecasting, an extra step is required.

###R (required)
Installing R simply requires a few simple commands, but after you are required to manually set an environment variable when the installation is finished.

#### installing R
Using a terminal, you enter the following commands:
```haxe
    sudo add-apt-repository "deb http://ftp.sunet.se/pub/lang/CRAN/bin/linux/ubuntu precise/"
    sudo apt-get update
    sudo apt-get install r-base
```
Now you should be ready to run R. If you run `make install` it should now be able to download and compile rErlang, and the rest of the project. 

#### rErlang
rErlang is our internal api for connecting Erlang and R. It is included as a dependency in our project and is automatically downloaded and compile when you run `make install`. It does require R to compile, so make sure you have done that first.

## Running the project:
This will download and install all dependencies.
> make install

## Running the elasticsearch server
This will run the elasticsearch server on your computer.
> make run_es

### Configuring ES
COMING SOON
## Run the application
> make run

## Running tests:
> make test