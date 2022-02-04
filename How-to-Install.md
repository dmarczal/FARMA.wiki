## How to Install

To install FARMA locally follow these instructions

### Prerequisite

First you need to install the follow packages

```
nodejs
libpq-dev
postgresql
postgresql-contrib
```

Second, you need to install the Python and Sympy Lib

```
sudo apt-get install python3-pip
pip3 install sympy
```

### Instalation

Clone the project repository using the command

`git clone https://github.com/dmarczal/FARMA.git`

### The project need this gems

If you doesn't have, install bundler.

`Run gem install bundler`

After this at root app run the follow command to install de dependecies

`Run bundle install`

### Set the Environment variables

In the FARMA directory there is an .env.example file, change the name to .env, and enter the information for your database.

```
 FARMA_DATABASE_USERNAME=user
 FARMA_DATABASE_PASSWORD=pwd
```

### Install JavaScript packages dependecies

```
yarn install
```

### Create database and tables

* DB: Run `rails db:create`
* Table: Run `rails db:migrate`


### Seed your DB

Run `rails db:seed`


## Start server and access de application

Run `rails s`
[FARMA](localhost:3000)