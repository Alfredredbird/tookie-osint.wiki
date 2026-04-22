
# Tookie-OSINT Scanner

## Options

- `-h, --help`  
  Show this help message and exit  

- `-u, --user USER`  
  Username to scan  

- `-U, --userfile USERFILE`  
  File path to username file  

- `-t, --threads THREADS`  
  Threads (default is 2)  

- `-d, --debug`  
  Enables debugging options  

- `-sk, --skipheaders`  
  Skip using random user agents  

- `-p, --proxy PROXY`  
  Proxy  

- `-W, --webscraper`  
  Toggle use of the web scraper  

- `-o, --output {txt,csv,json}`  
  Output format (txt, csv, json)  

- `-D, --delay DELAY`  
  Delay for web scraper page load  

- `-a, --all`  
  Show all results (positive and negative)  

- `-H, --harvest`  
  Web scrape data from sites  


## Examples

### Basic scan (default txt output)
```bash
tookie-osint -u alfred
````

### JSON output with 10 threads

```bash
tookie-osint -u alfred -o json -t 10
```

### Scan usernames from a file

```bash
tookie-osint -U users.txt -o csv
```

### Use proxy and show all results

```bash
tookie-osint -u alfred -p http://127.0.0.1:8080 -a
```

### Skip random headers

```bash
tookie-osint -u alfred --skipheaders
```

### Use web scraper

```bash
tookie-osint -u alfred -W -H
```

### Use a user file list

```bash
tookie-osint -U users.txt -t 20
```

