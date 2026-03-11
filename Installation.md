<html>
<body>
<!--StartFragment--><h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">Installation &amp; Setup</h1>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">This page contains the complete step by step guide to set up the Textile Quotation System on your local machine.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Prerequisites</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Before starting make sure you have the following installed:</p>
<div class="overflow-x-auto w-full px-2 mb-6">
Tool | Purpose | Download
-- | -- | --
Node.js v18+ | Runs the backend server | https://nodejs.org
MariaDB | Database server | https://mariadb.org
Git | Version control | https://git-scm.com
WSL (Linux) | Linux environment on Windows | Windows Store
IntelliJ IDEA | Development environment | https://www.jetbrains.com/idea/

</div><!--EndFragment-->
</body>
</html>Installation & Setup
This page contains the complete step by step guide to set up the Textile Quotation System on your local machine.

Prerequisites
Before starting make sure you have the following installed:
ToolPurposeDownloadNode.js v18+Runs the backend serverhttps://nodejs.org/MariaDBDatabase serverhttps://mariadb.org/GitVersion controlhttps://git-scm.com/WSL (Linux)Linux environment on WindowsWindows StoreIntelliJ IDEADevelopment environmenthttps://www.jetbrains.com/idea/
IntelliJ IDEA
Download IntelliJ IDEA Ultimate (Version 2025.2.6).
Use your university email ID to get a free JetBrains student licence for IDEA Ultimate at https://www.jetbrains.com/student/
WSL (Windows Subsystem for Linux)
Open PowerShell as Administrator and run:
bashwsl --install
Restart your computer after installation. This gives you a Linux terminal on Windows.
GitHub Repository
The project is hosted at:
https://github.com/Rewant1908/CSE250-TextileQuotation

Step 1 — Clone the Repository
bashgit clone https://github.com/Rewant1908/CSE250-TextileQuotation.git
cd CSE250-TextileQuotation
This downloads the project to your local machine and moves into the project folder.

Step 2 — Understanding Package Setup
When Node.js was first initialized for this project, the following command was run:
bashnpm init -y
PartMeaningnpmNode Package Manager — manages all project dependenciesinitInitializes a new Node.js project-yShort for --yes — automatically accepts all default settings and creates package.json
Dependencies Installed
bashnpm install express mariadb cors dotenv
PackagePurposeexpressWeb framework for handling routes and HTTP requestsmariadbDatabase driver to connect and run SQL queries on MariaDBcorsAllows the frontend to communicate with the backend across different portsdotenvLoads environment variables from .env file to keep passwords secure
Files Generated After Install
File / FolderPurposenode_modules/Contains all downloaded library files — never committed to GitHubpackage.jsonLists all dependencies and project metadatapackage-lock.jsonLocks exact versions for consistent environments across machines

Step 3 — Install Dependencies
bashcd backend
npm install
This reads package.json and installs all required packages into the node_modules folder.

Step 4 — Set Up the Database
Start your MariaDB server and run:
bashmariadb -u root -p -e "CREATE DATABASE kt_impex;"
mariadb -u root -p kt_impex < database/schema.sql
The first command creates the database. The second runs the schema file which creates all 4 tables — customers, products, quotations, quotation_items.

Step 5 — Configure Environment Variables
bashcp backend/.env.example backend/.env
Open backend/.env and fill in your actual credentials:
envDB_HOST=localhost
DB_USER=root
DB_PASS=your_mariadb_password
DB_NAME=kt_impex
PORT=5000

Never commit your real .env file to GitHub. It is listed in .gitignore for this reason.


Step 6 — Start the Server
bashcd backend
npm start
You should see:
🚀 Dealer Server running on port 5000
✅ MariaDB Connected to KT Impex Engine
If you see these two lines the backend is fully running.

Step 7 — Open the Frontend
Open frontend/index.html directly in your browser. The frontend connects to the backend at http://localhost:5000.

Common Errors & Fixes
ErrorCauseFixDB Connection ErrorWrong password in .envCheck DB_PASS in .envUnknown database kt_impexDatabase not createdRun Step 4 againCannot find moduleDependencies not installedRun npm install in backend folderPort 5000 already in useAnother process using port 5000Change PORT in .env to 5001permission deniedWSL file permission issueRun chmod +x on the file