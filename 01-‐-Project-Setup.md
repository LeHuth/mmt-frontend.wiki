## Install Nodejs

Node Version Manager (NVM) is a convenient tool that enables you to manage multiple versions of Node.js on your system. In this guide, we'll walk you through installing Node.js version ⚠⚠ _**16.14.0**_ ⚠⚠ using NVM on various systems.

<details>
<summary><h3> Linux (Ubuntu)</h3> </summary>
<ul>
<li> Open your terminal.</li>
<li> To download and install NVM, run the following command: <code>curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash</code></li>
<li> After the installation completes, close and reopen your terminal.</li>
<li> Source your shell configuration file: <code>source ~/.bashrc</code></li>
<li> Verify the installation by running: <code>nvm --version</code></li>
<li> To install Node.js 16.14.0, run the following command: <code>nvm install 16.14.0</code></li>
<li> Verify that the installation was successful by checking the version: <code>node --version</code></li>
</ul>
</details>

<details>
<summary><h3>Windows</h3></summary>
<ul>
<li><a href="https://github.com/coreybutler/nvm-windows/releases">Visit the NVM for Windows GitHub repository</a></li>
<li> Download the latest 'nvm-setup.zip' file from the 'Assets' section.</li>
<li> Extract the ZIP file and run the 'nvm-setup.exe' executable to start the installation process.</li>
<li> Follow the installation wizard, and after completing the installation, restart your computer.</li>
<li> Open a Command Prompt or PowerShell window and verify the installation by running: <code>nvm version</code></li>
<li> To install Node.js 16.14.0, run the following command: <code>nvm install 16.14.0</code></li>
<li> Verify that the installation was successful by checking the version: <code>node --version</code></li>
</ul>
</details>

<details>
<summary><h3>MacOS</h3></summary>
<ul>
<li> Open your terminal and run <code>curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash</code></li>
<li> After the installation completes, close and reopen your terminal.</li>
<li> Verify the installation by running: <code>nvm --version</code></li>
<li> To install Node.js 16.14.0, run the following command: <code>nvm install 16.14.0</code></li>
<li> Verify that the installation was successful by checking the version: <code>node --version</code></li>
<ul>
</details>

<h2>Install Yarn</h2>

Yarn is a popular package manager for JavaScript projects that provides an alternative to npm. In this guide, we'll walk you through installing Yarn on Windows, macOS, and Ubuntu.

<code> npm install --global yarn </code>

<h4>Alternatives</h4>
<details>
<summary><h3> Linux (Ubuntu)</h3></summary>
<ul>
<li> Open your terminal.</li>
<li> Configure the Yarn repository and import the repository's GPG key by running: <code>curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list</code></li>
<li> Update the package list and install Yarn: <code>sudo apt-get update</code> and <code>sudo apt-get install yarn</code></li>
<li> Verify the installation by running: <code>yarn --version</code></li>
</ul>
</details>
<details>
<summary><h3> Windows</h3></summary>
<ul>
<li><a href="https://classic.yarnpkg.com/en/docs/install/#windows-stable">Visit the Yarn official website</a></li>
<li> Download the latest 'Yarn-1.xx.x.msi' file (replace 'xx' with the version number).</li>
<li> Run the downloaded 'Yarn-1.xx.x.msi' installer and follow the installation wizard.</li>
<li> After completing the installation, restart your computer.</li>
<li> Open a Command Prompt or PowerShell window and verify the installation by running: <code>yarn --version</code></li>
</ul>
</details>
<details>
<summary><h3> MacOS</h3></summary>
<ul>
<li> Open your terminal.</li>
<li> If you don't have Homebrew installed, run the following command to install it: <code>/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"</code></li>
<li> Install Yarn using Homebrew: <code>brew install yarn</code></li>
<li> Verify the installation by running: <code>yarn --version</code></li>
</ul>
</details>

## Install MongoDB
Please follow the [official guide](https://www.mongodb.com/docs/manual/administration/install-community/)


## Clone and start projects
* Clone the Git repository by running the following command in your terminal/command prompt:<br> `git clone git@github.com:LeHuth/mmt-frontend.git` and `git clone git@github.com:LeHuth/mmt-backend.git`
* Navigate into the cloned repository by running the following command in your terminal/command prompt:<br> `cd <repository_name>`
* Install the project's dependencies using Yarn by running the following command in your terminal/command prompt:<br> `yarn install`

### Start the Frontend
* Open your terminal/command prompt and navigate to the root directory of the cloned repository.
* add a `.env` file to the root of the directory with the following entries:
  * JWT_SECRET=
  * NUXT_JWT_SECRET=
  * MAPTILER_KEY=
  * BASE_URL=http://localhost:8080
  * GOOGLE_MAPS_API_KEY=
* Run `yarn dev`

### Start the Backend
* Open your terminal/command prompt and navigate to the root directory of the cloned repository.
* add a `.env` file to the root of the directory with the following entries:
  * MONGO_URI=your-mongo-key
  * PORT=8080
  * JWT_SECRET=secret-jwt-key
  * GC_KEY_FILE=
  * STRIPE_SECRET_KEY=
  * STRIPE_PUBLIC_KEY=
  * MAILTRAP_API_KEY=
  * BASE_URL=
  * STRIPE_WEBHOOK_SECRET=
* Run `yarn start`

⚠⚠ **.env file is required to run the project!** ⚠⚠

### Available commands
#### Frontend
* yarn dev (default development mode)
* yarn build
* yarn run
* yarn start
* yarn generate

***
#### Backend
* yarn start
* yarn test
* yarn dev (default development mode)
* yarn swagger-autogen