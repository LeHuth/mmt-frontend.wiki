## Install Nodejs

Node Version Manager (NVM) is a convenient tool that enables you to manage multiple versions of Node.js on your system. In this guide, we'll walk you through installing Node.js version 16.14.0 using NVM on various systems.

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
<li><a href="[https://www.example.com/my great page](https://github.com/coreybutler/nvm-windows/releases)">Visit the NVM for Windows GitHub repository</a></li>
<li> Download the latest 'nvm-setup.zip' file from the 'Assets' section.</li>
<li> Extract the ZIP file and run the 'nvm-setup.exe' executable to start the installation process.</li>
<li> Follow the installation wizard, and after completing the installation, restart your computer.</li>
<li> Open a Command Prompt or PowerShell window and verify the installation by running: <code>nvm version</code></li>
<li> To install Node.js 16.14.0, run the following command: <code>nvm install 16.14.0</code></li>
<li> Verify that the installation was successful by checking the version: <code>node --version</code></li>
</ul>
</details>
### MacOS
* Open your terminal and run `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash`
* After the installation completes, close and reopen your terminal.
* Verify the installation by running: `nvm --version`
* To install Node.js 16.14.0, run the following command: `nvm install 16.14.0`
* Verify that the installation was successful by checking the version: `node --version`

## Install Yarn

Yarn is a popular package manager for JavaScript projects that provides an alternative to npm. In this guide, we'll walk you through installing Yarn on Windows, macOS, and Ubuntu.

### Linux (Ubuntu)
* Open your terminal.
* Configure the Yarn repository and import the repository's GPG key by running: `curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list`
* Update the package list and install Yarn: `sudo apt-get update` and `sudo apt-get install yarn`
* Verify the installation by running: `yarn --version`


### Windows
* [Visit the Yarn official website](https://classic.yarnpkg.com/en/docs/install/#windows-stable)
* Download the latest 'Yarn-1.xx.x.msi' file (replace 'xx' with the version number).
* Run the downloaded 'Yarn-1.xx.x.msi' installer and follow the installation wizard.
* After completing the installation, restart your computer.
* Open a Command Prompt or PowerShell window and verify the installation by running: `yarn --version`

### MacOs
* Open your terminal.
* If you don't have Homebrew installed, run the following command to install it: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
* Install Yarn using Homebrew: `brew install yarn`
* Verify the installation by running: `yarn --version`