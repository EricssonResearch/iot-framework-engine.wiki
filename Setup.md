NOTE THAT THESE INSTRUCTIONS MIGHT ONLY WORK WITH THE UBUNTU 12.04 LTS 64bit RELEASE

To run the project, you first need to make sure that you have erlang and R installed.

## Install Erlang:
Download erlang: 
http://packages.erlang-solutions.com/erlang/esl-erlang/FLAVOUR_1_general/esl-erlang_16.b.1~ubuntu~precise_amd64.deb

Install it:
sudo dpkg -i <deb file>

## Install R:
`sudo add-apt-repository "deb http://ftp.sunet.se/pub/lang/CRAN/bin/linux/ubuntu precise/"`
 
`sudo apt-get update`

`sudo apt-get install r-base`

Now you have R! Now you need to install the forecast package in R. This is done by starting R using the command 'R' and running the function 'install.packages'. You may be prompted with a question, just press 'Y'.

`$ R`

`> install.packages("forecast")`

`> q()`

`$`

Done!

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