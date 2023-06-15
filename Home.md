Welcome to the xip wiki!

XploR pip is a standalone application used for downloading and managing blueprints. Download [link](https://github.com/xplor-studio/xip/releases).

# Prerequisite
- python==3.8.10

    - setuptools
    - wheel

# User Guide
The xip has significant functionalities:

- <b>signup</b>: sign up for a free account or sign up [here](https://xplor.soc.one/panel/welcome)
- <b>install</b>: download and install blueprints from the [Registry](https://registry.soc.one/)
- <b>uninstall</b>: uninstall installed blueprints on the local machine
- <b>show</b>: show the information of installed blueprints
- <b>list</b>: list all installed blueprints and show all blueprints on the Registry

To get more information:
``` bash
$ xip --help
      _  __     __     ___             
     | |/_/__  / /__  / _ \            
    _>  </ _ \/ / _ \/ , _/            
   /_/|_/ .__/_/\___/_/|_|             
       /_/   Explore your SoC Design!  

usage: xip [-h] [--version] [--xplor-home <path>] [--init]  ...

A Blueprint manager CLI

optional arguments:
  -h, --help           show this help message and exit

Commands:
  
    signup             Sign up for a free account.
    install            Install a blueprint.
    uninstall          Uninstall a blueprint.
    show               Show the information of a blueprint.
    list               List installed blueprints.

General options:
  --version            Show version and exit.
  --xplor-home <path>  Set the XploR workspace and set $XPLOR_HOME=<path> if it not exists (Default: /home/ubuntu/.xplor).
  --init               Initialize the credentials file in the Xplor workspace and exit
```

To get more info about subcommands (signup, install, uninstall, show, list):
``` bash
$ xip install --help
      _  __     __     ___             
     | |/_/__  / /__  / _ \            
    _>  </ _ \/ / _ \/ , _/            
   /_/|_/ .__/_/\___/_/|_|             
       /_/   Explore your SoC Design!  

usage: xip install [-h] [--no-deps] [--upgrade] blueprint

positional arguments:
  blueprint   The name of the blueprint to install.

optional arguments:
  -h, --help  show this help message and exit.
  --no-deps   Install a blueprint without dependencies.
  --upgrade   Upgrade a blueprint to the newest available version.
```

## Authentication
### Sign up for an account

To view all blueprints on Blueprint Registry and install them, users must sign up for an account at [here](https://xplor.soc.one/panel/welcome) or with `xip signup` command:

``` bash
$ xip signup
      _  __     __     ___             
     | |/_/__  / /__  / _ \            
    _>  </ _ \/ / _ \/ , _/            
   /_/|_/ .__/_/\___/_/|_|             
       /_/   Explore your SoC Design!  

[   0.060] Setup the workspace
[   0.060] The XploR's workspace folder already exists!
/home/dongnh/.xplor/blueprints
[   0.061] Getting the Registration Flow.
https://xplor.soc.one/.ory/kratos/public/self-service/registration?flow=5713986c-5675-4b15-9c27-169c68345bee
[   1.142] Getting email and password.
Enter your email: staff@soc.one
Enter your password: 
Re-enter your password: 
[  17.868] Signing up.
[  19.770] Sign up successfully.
[Notice] Please activate your account now by clicking the link in the activation email to access all our features and services.
```
> **Note:** Please activate your account now by clicking the link in the activation email to access all our features and services.


### Sign in

After signing up, users can authenticate with the Blueprints Registry by the following command:

``` bash
$ xip --init
      _  __     __     ___             
     | |/_/__  / /__  / _ \            
    _>  </ _ \/ / _ \/ , _/            
   /_/|_/ .__/_/\___/_/|_|             
       /_/   Explore your SoC Design!  

[   0.060] Setup the workspace
[   0.060] The XploR's workspace folder created successfully!
/home/dongnh/.xplor/blueprints
Cannot find the credentials file in /home/dongnh/.xplor
Enter your username: staff@soc.one
Enter your password: 
```

xip installer will require the username and password created in [here](https://xplor.soc.one/panel/welcome) for login. If login successfully, it will ask users to save the username and encoded password in a credentials file. 

``` bash
Enter your username: staff@soc.one
Enter your password: 
Login successully!
Would you like to save username and password to the credentials file? [y/n]
(This action will create a new credentials file or update the current credentials file):
```

## xip install

- To install a blueprint with dependencies:
``` bash
xip install riscv-xplor-elf
```

- To install without dependencies:
``` bash
xip install riscv-xplor-elf --no-deps
```

- To upgrade blueprints to latest version:
``` bash
xip install --upgrade riscv-xplor-elf
```

## xip show

To show information of the installed blueprint:

``` bash
$ xip show riscv64-xplor-linux
      _  __     __     ___             
     | |/_/__  / /__  / _ \            
    _>  </ _ \/ / _ \/ , _/            
   /_/|_/ .__/_/\___/_/|_|             
       /_/   Explore your SoC Design!  

[   0.003] Setup the workspace
[   0.004] The XploR's workspace folder already exists!
/home/dongnh/.xplor/blueprints
Name: riscv64-xplor-linux
Version: 1.0
Summary: RISC-V Embedded Linux 64-bit Toolchain
Home-page: http://xplor.design
Author: SoC.One Inc.
Author-email: info@soc.one
License: Free
Location: /home/dongnh/.xplor/blueprints
Requires: rootfs
Required-by: 
```

## xip uninstall

To uninstall the installed blueprint:

``` bash
$ xip uninstall qemu
      _  __     __     ___             
     | |/_/__  / /__  / _ \            
    _>  </ _ \/ / _ \/ , _/            
   /_/|_/ .__/_/\___/_/|_|             
       /_/   Explore your SoC Design!  

[   0.003] Setup the workspace
[   0.003] The XploR's workspace folder already exists!
/home/dongnh/.xplor/blueprints
Found existing installation: qemu 1.0
Uninstalling qemu-1.0:
  Successfully uninstalled qemu-1.0
```

## xip list

- To list all installed blueprints on the local machine:

```bash
$ xip list
      _  __     __     ___             
     | |/_/__  / /__  / _ \            
    _>  </ _ \/ / _ \/ , _/            
   /_/|_/ .__/_/\___/_/|_|             
       /_/   Explore your SoC Design!  

[   0.004] Setup the workspace
[   0.004] The XploR's workspace folder already exists!
/home/dongnh/.xplor/blueprints
Package             Version
------------------- -------
qemu                1.0    
riscv64-xplor-linux 1.0    
rootfs              1.0    
```

- To list all blueprints on the Registry:

```bash
$ xip list --on-registry
      _  __     __     ___             
     | |/_/__  / /__  / _ \            
    _>  </ _ \/ / _ \/ , _/            
   /_/|_/ .__/_/\___/_/|_|             
       /_/   Explore your SoC Design!  

[   0.004] Setup the workspace
[   0.004] The XploR's workspace folder already exists!
/home/dongnh/.xplor/blueprints
[   3.723] Getting data from registry.
[   4.750] Information of all blueprints on Registry:
+------+------------------------------+---------------+---------------+-----------+------------------+----------------------------+
|   No | Name                         | Version       | Versions      | License   | Classifier       | Requires                   |
+======+==============================+===============+===============+===========+==================+============================+
|    1 | openocd                      | 1.0.0         | 1.0.0         | Free      | Software         |                            |
+------+------------------------------+---------------+---------------+-----------+------------------+----------------------------+
|    2 | qemu                         | 1.0.0         | 1.0.0         | Free      | Software,        |                            |
|      |                              |               |               |           | Platform         |                            |
+------+------------------------------+---------------+---------------+-----------+------------------+----------------------------+
|    3 | riscv-xplor-elf              | 1.0.0         | 1.0.0         | Free      | Software         |                            |
+------+------------------------------+---------------+---------------+-----------+------------------+----------------------------+
|    4 | riscv32-xplor-linux          | 1.0.0         | 1.0.0         | Free      | Software         | rootfs                     |
+------+------------------------------+---------------+---------------+-----------+------------------+----------------------------+
|    5 | riscv32-xplord-linux         | 1.0.0         | 1.0.0         | Free      | Software         | rootfs                     |
+------+------------------------------+---------------+---------------+-----------+------------------+----------------------------+
|...
```

By default, the data is displayed in table format.  Users can customize their views by adding the `--format` option. The available options are tabular and JSON.

``` bash
$ xip list --on-registry --format json
      _  __     __     ___             
     | |/_/__  / /__  / _ \            
    _>  </ _ \/ / _ \/ , _/            
   /_/|_/ .__/_/\___/_/|_|             
       /_/   Explore your SoC Design!  

[   0.004] Setup the workspace
[   0.004] The XploR's workspace folder already exists!
/home/dongnh/.xplor/blueprints
[   3.662] Getting data from registry.
[   4.618] Information of all blueprints on Registry:
{
    "openocd-1.0.0": {
        "Metadata-Version": "1.1",
        "Name": "openocd",
        "Version": "1.0.0",
        "Summary": "Open On-Chip Debugger",
        "Home-page": "http://xplor.design",
        "Author": "SoC.One Inc.",
        "Author-email": "info@soc.one",
        "License": "Free",
        "Description": "OpenOCD aims to provide debugging, in-system programming and boundary-scan testing for embedded target devices",
        "Platform": [
            "Windows",
            "Linux"
        ],
        "Classifier": [
            "Software"
        ],
        "Requires": [],
        "Size": "7.68 MB"
    }
    "qemu-1.0.0": {
    ...
```

Users can access another option known as `--filter`, which facilitates displaying blueprint information based on their type. Blueprint types for display using `--filter` include <b>software</b>, <b>hardware</b>, <b>cores</b>, <b>platforms</b>, <b>examples</b> or all (using the <b>none</b> option). 

``` bash
$ xip list --on-registry --filter examples
      _  __     __     ___             
     | |/_/__  / /__  / _ \            
    _>  </ _ \/ / _ \/ , _/            
   /_/|_/ .__/_/\___/_/|_|             
       /_/   Explore your SoC Design!  

[   0.004] Setup the workspace
[   0.004] The XploR's workspace folder already exists!
/home/dongnh/.xplor/blueprints
[   3.649] Getting data from registry.
[   4.600] Information of examples blueprints on Registry:
+------+---------------------------+-----------+------------+-----------+--------------+----------------------------+
|   No | Name                      | Version   | Versions   | License   | Classifier   | Requires                   |
+======+===========================+===========+============+===========+==============+============================+
|    1 | baremetal-neorv32-de2115  | 1.0.0     | 1.0.0      | Free      | Example      | bitstream-de2115-neorv32,  |
|      |                           |           |            |           |              | riscv-xplor-elf            |
+------+---------------------------+-----------+------------+-----------+--------------+----------------------------+
|    2 | baremetal-vexriscv-agilex | 1.0.0     | 1.0.0      | Free      | Example      | bitstream-agilex-vexriscv, |
|      |                           |           |            |           |              | riscv-xplor-elf            |
+------+---------------------------+-----------+------------+-----------+--------------+----------------------------+
...
```
