You'll need to install multiple components to set up a local development environment on your machine.

### Install Git ###
- [Git Download Page](https://git-scm.com/downloads)

### Install Node.js v18 ###
(You can use NVM to handle the active version of Node.js on your local machine if you work with several versions of it) - [Node.js 18 LTS Installation Guide for Ubuntu](https://techviewleo.com/how-to-install-node-js-18-lts-on-ubuntu/?expand_article=1)
And install `yarn`.

### Clone the project's source code ###
Clone the project's source code from this [repository](https://gitlab.com/pivot-dev/PRIDE-C/pride-c-app.git) and checkout the dev branch:


`git clone https://gitlab.com/pivot-dev/PRIDE-C/pride-c-app.git`

`git checkout dev`

### Setting up DHIS2 environment ###
To set up the development environment with DHIS2 as the backend server, run this command:

`npx dhis-portal --target=<DHIS2_instance_URL>`

To work with the instance hosted on the AWS server, run:

`npx dhis-portal --target=https://pridec.pivot-dashboard.org/demo)`

### Get it running on your local machine ###
Navigate to the folder where the project's source code is saved, 
run `yarn` or `yarn install` to install all dependencies, 
and execute `yarn start` to launch the application.

A login box will appear in your browser pointed at `http://localhost:3000` 
use `admin` as the username and `district` as the password.