## Repository cloning

```
git clone https://github.com/rotaract-nitk/roto-website-mysql.git
``` 

### Install Node and NPM
```
sudo apt install nodejs
```

## Database Setup

### Mysql Installation

You can install MySQL-Server using the following instructions on page [MySQL-Setup-Ubuntu-20.04](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04).

**Note**: After this setup, you should be able to run  MySQL using this command:
```
mysql -u <your_user> -p 
```

### Create a new Database
```
mysql -u root -p -e "CREATE DATABASE rotaract-dev"
```