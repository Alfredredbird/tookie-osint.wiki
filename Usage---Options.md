### Options:

After you start the tool and enter a username, you will be able to reach the Usage screen by typing `-h`.
Everything is very self-explanatory. If you can't figure it out, there is a full description of them below.


        -h  | --help |
        -r  | --read | (Reads Last Search Results) 
        -p  | --ping | (pings website)
        -q  | --quit | (Quits)
        -lp |        | (Gives A List Of Possible Working Proxys)
            |        | Types:
            |        |
            |        |       http   ⥴ /http.txt
            |        |       socks4 ⥴ /socks4.txt
            |        |       socks5 ⥴ /socks5.txt
            |        |
        -gsl|        | (Generates Random Sites And Tests Them)
            |        |  Ussage:
            |        |     [LENGTH]
            |        |        [AMOUNT]
            |        |           [TYPE] 
            |        |              [OPTIONS]
            |        |
        -a  |        | (Shows Everything) 
            |        | Error ID's:
            |        |   
            |        |      S ⥴ SSL Error  
            |        |      H ⥴ HTTP Error  
            |        |      T ⥴ Connection Timeout   
            |        |      R ⥴ Retry Error  
            |        |      P ⥴ Proxy Error  
            |        |      C ⥴ Connection Error  
            |        |      I ⥴ Invalid URL  
            |        |      N ⥴ Header Error 
            |        |      CE ⥴ Chunk Error  
            |        |      TR ⥴ To Many Redirects
            |        |
            |        +-----------------------------------------
        -N  | --nsfw | (Points NSFW Sites)    
        -ec |        | (Prints The Returned Status Code)
        -s  |        | (Starts The Program)
        -d  |        | (Allows Redirects "Might Not Be Accurate")
        -c  |        | (Connects To A Proxy Server)
            |        | Format [Type] [Ip] [Port] 
        -f  |        | Runs A Fast Scan    
        -O  |        | Checks Accounts From A List
        -S  |        | Downloads A Websites HTML File
        -u  |        | Prints The Requested Username
        -ls |        | Prints The Files In ./alfred
       -Cat |        | Reads The Inputed File
   --Config |        | Edits The Config. 
     --Wiki |        | Prints Wiki Pages



### -h 
prints the help menu

you can use `--help` to show the help menu also.
### -r
This option prints the contents of the last saved file.

It also prints the contents of the inputted file for the `-o` option.

Alternatively, you can use `--read` to read the last save as well.
### -p
This option allows you to manually test a website's up-status or to test if the URL possibly exists.

Alternatively, you can use `--ping` to ping as well.

### -q
This exits the program. 

Alternatively, you can use `--quit` to exit as well.


### -lp
This option prints out the contents of the proxies Alfred comes with. 

At the moment Alfred only supplies `http`, `socks4`, and `socks5`.

The list of proxies can be found in `/alfred/proxys/`

### -gsl
The `-gsl` option is used to generate lists of possible working websites.

It requires a `[LENGTH]` of the url, and a `[AMOUNT]` of times it will generate sites.

It requires a `[TYPE]` which can be `.com, .net, .xyz, etc` Alternately, you can use `-a` for the `[OPTIONS]` as it tests multiple url extensions.

### -a 
The `-a` option is really straight forward, it shows all the sites it tested. It prints `[-]` for a possible non-working site and `[+]` for a working site. 
It also prints the sites that returned an error, the ID's are listed below.

           [S] S ⥴ SSL Error
           [H] H ⥴ HTTP Error
           [T] T ⥴ Connection Timeout
           [R] R ⥴ Retry Error
           [P] P ⥴ Proxy Error
           [C] C ⥴ Connection Error
           [I] I ⥴ Invalid URL
           [N] N ⥴ Header Error
           [CE] CE ⥴ Chunk Error


### -N
The `-N` option points out NSFW sites that it scanned.
You can also use `--nsfw` as well.

### -ec
This option prints out the returned error codes. It is paired very well with `-a`

### -s
Starts Alfred.

### -d
This allows the websites to redirect you before getting the error codes. This type of scan is not `100%` accurate.

### -c 
This option allows you to use a proxy. It requires a `[Type]` like `http` or `socks4` then it need a `[Ip]` Finally it needs a `[Port]` 

### -f 
This runs a scan based on a smaller site list that is located in `/alfred/fsites.json`. The scan is a lot faster than a normal scan

### -O
This option allows you to check for usernames based on a custom site list.

### -S
This option is often confused with the `-s` option. However, they both do separate things. The `-S` option downloads a site's `.html` file from their site.

### -Tor (beta)
The `-Tor` option is currently in beta hence the title. By using it, you can access Dark Alfred which allows you to search for sites on the dark web. Read More here: [Dark Alfred Documentation](https://github.com/Alfredredbird/alfred/wiki/Dark-Alfred)

### -u
prints the inputted username.

### -ls
prints every file in the `./alfred` folder.

### -Cat
This option reads the content of the requested file.

### --Config
The config editor.

### --Wiki
This option prints the Wiki Pages. It can be used before you run Alfred.

### --Clear
This clears the terminal and can be ran with `clear` or `Clear` or `--Clear`.

# More documentation will be available soon. Thanks for your patience.


