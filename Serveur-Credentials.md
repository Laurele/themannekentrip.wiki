## FTP
url: ftp.cluster003.ovh.net  
login: themannetd  
password: Titaestcool87  

## DATABASE
host: mysql55-55.perso  
db name: themannetdwp  
user: themannetdwp  
password: 8JFmRFsPPAy6  

## Git-ftp
### Setup
git config git-ftp.url ftp.cluster003.ovh.net  
git config git-ftp.user themannetd  
git config git-ftp.password Titaestcool87  

### Upload all files
git ftp init

### Or if the files are already there
git ftp catchup