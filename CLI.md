# The Command Line Interface

## Description

The command line has a `help` command who describe all commands available and theirs associated flags (global or command specific).

## Example of default output
```
NAME:
   Vulnerobot - Index CVE related to a list of progs

USAGE:
   vulnerobot [global options] command [command options] [arguments...]

VERSION:
   testing

COMMANDS:
     collect, c  Collect CVE from modules and add them to database
     list, l     List known CVE in database from a application list
     info, i     Display global info like the of list plugins availables
     web, w      Start a web server to display result.
     help, h     Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --debug, -d    Turns on verbose logging [$DEBUG]
   --help, -h     show help
   --version, -v  print the version
```


## Collecting data (collect command)

In order to detect impacted components first we need to update the local database with information.

The easiest command would be ```./vulnerobot collect```

But you can also configure where to find the components configuration with the flag : ```--config my/path/to/config```
limiting the started plugins with the flag : ```--plugins plugin1,plugin2```