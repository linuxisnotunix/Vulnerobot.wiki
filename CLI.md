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



## Display app information (info)

Permit to view and report information on the current application capabilities (plugins) and configuration (components)

The easiest command would be ```./vulnerobot info```

But you can also configure where to find the components configuration with the flag : ```--config my/path/to/config```

The output is a json format object in stdout and log information on stderr. This permit to view log and redirect the payload to a pipe/file like this ```./vulnerobot info > output.json```.

#### Full command detail :
```
NAME:
   vulnerobot info - Display global info like the of list plugins availables

USAGE:
   vulnerobot info [command options] [arguments...]

DESCRIPTION:
   Ask each modules to describe itself.

OPTIONS:
   --config value, -c value  Application list to monitor (default: "data/configuration")
```

#### Example of output (stdout) :
```
{"Plugins":["DUMMY","NVD","ANSSI"],"Components":[{"CPE":"cpe:/o:canonical:ubuntu_linux:12.04","Function":"FP1,FP3","Name":"Ubuntu","Version":"12.04"},{"CPE":"cpe:/o:canonical:ubuntu_linux:16.10","Function":"FP1,FP2","Name":"Ubuntu","Version":"16.10"},{"CPE":"cpe:/o:microsoft:windows_7","Function":"FP2,FP3","Name":"Microsoft Windows","Version":"7"},{"CPE":"cpe:/o:microsoft:windows_8.1","Function":"FP2","Name":"Microsoft Windows","Version":"8.1"},{"CPE":"cpe:/a:mozilla:firefox:48","Function":"FP2","Name":"Mozilla Firefox","Version":"48"},{"CPE":"cpe:/a:adobe:acrobat_dc:15.006.30173","Function":"FP1,FP2","Name":"Adobe Acrobat DC","Version":"15.006.30173"},{"CPE":"cpe:/a:adobe:acrobat_reader:11.0.04","Function":"FP1,FP3","Name":"Adobe Reader","Version":"11.0.04"}]}
```



## Collecting data (collect)

In order to detect impacted components first we need to update the local database with information.

The easiest command would be ```./vulnerobot collect```

But you can also configure where to find the components configuration with the flag : ```--config my/path/to/config```
limiting the started plugins with the flag : ```--plugins plugin1,plugin2```

#### Full command detail :
```
NAME:
   vulnerobot collect - Collect CVE from modules and add them to database

USAGE:
   vulnerobot collect [command options] [arguments...]

DESCRIPTION:
   Ask each modules to update their database of known vulnerability based on application list.

OPTIONS:
   --config value, -c value   Application list to monitor (default: "data/configuration")
   --plugins value, -p value  Plugins to load (all or separated by comma) (default: "all")
   --force, -f                Force reload of data
   --no-progress              Don't display progress bar
```