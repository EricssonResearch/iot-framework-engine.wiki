To run the project, you first need to make sure that you have erlang and R installed.

### Install Erlang:

### Install R:
`sudo add-apt-repository "deb http://ftp.sunet.se/pub/lang/CRAN/bin/linux/ubuntu precise/"`
 
`sudo apt-get update`

`sudo apt-get install r-base`

Now you have R! Now you need to install the forecast package in R. This is done by starting R using the command 'R' and running the function 'install.packages'. You may be prompted with a question, just press 'Y'.

`$ R`

`> install.packages("forecast")`

`> q()`

`$`

Done!
### Running the project:
> make install

This will download and install all dependencies.

### Running the elasticsearch server
> make run_es

### Run the application
> make run

### Running tests:
> make test