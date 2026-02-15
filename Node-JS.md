# package development
Account: https://www.npmjs.com/
vijay-cse250

# initialize Node
npm init -y : created a package.json file\ 
npm : node package manager\
init: initialize\
-y: short form of -yes, automate the default requirements\
npm install express mysql2 cors dotenv: installs a specific set of\
Node.js dependencies required to build a modern, secure web backend (typically a REST API) that connects to a database

# Backend Dependencies Setup
The following packages were installed to build a secure REST API:\
express: Web framework for handling server routes and HTTP requests.\
mysql2: Database driver to execute SQL queries and manage MySQL connections.\
cors: Middleware to enable Cross-Origin Resource Sharing (allows frontend-to-backend communication).\
dotenv: Manages environment variables to keep sensitive data (like DB passwords) secure.\

## Installation Results:
node_modules/: Directory created to store the downloaded library files.\
package.json: Updated with these packages listed under dependencies.\
package-lock.json: Generated to lock specific versions for consistent environments.\