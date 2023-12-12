# Modules
In this section of the WiKi, you will find everything you need to know about the modules we use.

Our modules can be found in `/alfred/modules/`.

## Importing 

after you installed alfred with pip, you can import our modules with:

      
      from alfred_osint.modules.(module file name) import *
You can find the name of the module files in `/alfred/modules/`


## redirects1()
This module allows the user to change whether Alfred would let a site redirect it.
It can take two options `True` and `False`. It's recommended to not use it or set it to `False` because it is inaccurate.

## logo()
This module prints our logo. However, it still needs the username so we pass the `uname` variable.

## siteDownloader()
This module allows the user to download the `HTML` file from a site. We are still working on adding the `CSS` file as well.
This module requires the `input1` and `modes` variables to be passed into it.

## list_proxys()
This module prints the requested list of proxies stored in `/alfred/proxys/`.
Yes, we are aware we spelled `list_proxys()` wrong.

## read_save()
This option reads the last save located in `USER/Downloads/usernames.alfred` 
If the `-o` is used, Alfred will read the list selected.
The `slectpath` is required but isn't used unless the `-o` option was used before it.

## ping()
This module pings the inputted `URL` and returns the error code.

## print_help()
This module is straightforward. It prints the help menu.

## siteListGen()
This module randomly generates a random string then makes it into a `URL` then it tests it and adds it to a list if it's up.
It requires the following variables `console, testall, get_random_string,domain_extensions, uname`. More can be found about it and its function [Here](https://github.com/Alfredredbird/alfred/wiki/Usage---Options#-gsl)

## qexit()
Exits the program.

## proxyCheck()
This module tests the inputted proxy and adds it to a list if it's working. It requires `modes` and `input1`. You can find more about it [Here](https://github.com/Alfredredbird/alfred/wiki/Usage---Options#-c)

## timeoutC()
This module is used for setting the max timeout. The timeout controls how long it waits for a site to respond. It only takes numbers and no decimals. It requires `modes` and `input1`.

## darkAlfred() (Beta)

The Dark Alfred module starts the dark browser and allows Alfred to search on the dark web. This is still in beta so this module might be removed in the future. It needs the `console` and `uname` variables.

## printFiles()
This module prints the items in the `/alfred/` folder. Read line `677` there is something funny there lol

## catFile()
This module prints the contents of the requested file. This module requires the `file_path` variable.

## configEditor()
This module is the module that handles all of the changes to the config. It requires the `config` variable.

## scriptDownloader()
This module will download the `CSS` and `JavaScript` files from the requested sites. This module needs a path and a file extension.

## dirDump()

This module clears the files in the `./downloadedSites/` directory.

## returntoAlfred()
This module is a simple timer to return the user back to Alfred. This helps clean up the code.

## wiki()
Print wiki info.
