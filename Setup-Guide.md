# Setup Guide

Use this guide to setup local development for your computer.

- [Mac OS Guide](#mac-os)

## Mac OS

### Install Dependencies

Feel free to skip any steps that are not necessary depending on your computer's current installations.

1. Install Homebrew

2. Install Node JS

3. Install MySQL

4. Create your local MySQL username and password by running the following (replace `YOUR_PASSWORD`):

```shell
$ mysqladmin -u root password 'YOUR_PASSWORD'
```


5. Download the source code from this Github repository.

### Setup your local database
1. Login to MySQL in the command line and enter your password when prompted:

```shell
$ mysql -u root -p
```


2. Create your local Morena database:

```shell
mysql> create database morena;
```


3. Quit the MySQL command line client:

```shell
mysql> quit;
```


4. Navigate to the `morena-web/db` folder:

```shell
$ cd /path/to/morena-web/db
```


5. Run the following to load the `morena.sql` file into your local, entering your database password when prompted:

```shell
$ mysql -u root -p morena_test < morena.sql 
```


6. Copy `knexfile-example.js` and create your own by running:

```shell
$ cp db/knexfile-example.js db/knexfile.js
```


7. Update `YOUR_PASSWORD` in `knexfile.js` to match your database local login info

8. Run the knex migrations:

```shell
$ knex --knexfile=./db/knexfile.js migrate:latest
```

Done! 🎉