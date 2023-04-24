## Install Nodejs

Node Version Manager (NVM) is a convenient tool that enables you to manage multiple versions of Node.js on your system. In this guide, we'll walk you through installing Node.js version 16.14.0 using NVM on various systems.

### Linux (Ubuntu)
* Open your terminal.
* To download and install NVM, run the following command: `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash`
* After the installation completes, close and reopen your terminal.
* Source your shell configuration file: `source ~/.bashrc`
* Verify the installation by running: `nvm --version`
* To install Node.js 16.14.0, run the following command: `nvm install 16.14.0`
* Verify that the installation was successful by checking the version: `node --version`

### Windows
* [Visit the NVM for Windows GitHub repository](https://github.com/coreybutler/nvm-windows/releases)
* Download the latest 'nvm-setup.zip' file from the 'Assets' section.
* Extract the ZIP file and run the 'nvm-setup.exe' executable to start the installation process.
* Follow the installation wizard, and after completing the installation, restart your computer.
* Open a Command Prompt or PowerShell window and verify the installation by running: `nvm version`
* To install Node.js 16.14.0, run the following command: `nvm install 16.14.0`
* Verify that the installation was successful by checking the version: `node --version`

### MacOS
* Open your terminal and run `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash`
* After the installation completes, close and reopen your terminal.
* Verify the installation by running: `nvm --version`
* To install Node.js 16.14.0, run the following command: `nvm install 16.14.0`
* Verify that the installation was successful by checking the version: `node --version`

## Install Yarn

### Linux (Ubuntu)

### Windows
* Run `npm i -g yarn` in your cmd

### MacOs