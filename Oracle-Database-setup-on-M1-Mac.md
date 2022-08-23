This guide will walkthrough the steps to setup an Oracle database instance on the M1 Mac and connect to a Node.js application.

## Install Colima:
1. Uninstall Docker desktop if it is already installed.
2. Using Homebrew or another package manager, install Colima. More info at https://github.com/abiosoft/colima
```
# Homebrew
brew install colima

# MacPorts
sudo port install colima

# Nix
nix-env -iA nixpkgs.colima
```

3. Reinstall Docker desktop
4. Confirm you are in the correct docker context by running:
```
docker context ls
```
5. Start a Colima instance with at least 21 GB of disk space and 2 GB of memory.
```
colima start --cpu 1 --memory 2 --disk 21
```

## Install Oracle database
1. Navigate to the Oracle container registry and create a free account if you do not have one.
2. Go to the enterprise database container page and accept the user license agreement for the database container.
3. Login to Oracle through Docker in your terminal.
4. Pull and start a prebuilt Oracle database image from the Oracle image repository by running command:
```
docker run -d --name <container_name> \
 -p <host_port>:1521 -p <host_port>:5500 \
 -e ORACLE_SID=<your_SID> \
 -e ORACLE_PDB=<your_PDBname> \
 -e ORACLE_PWD=<your_database_password> \
 -v [<host_mount_point>:]/opt/oracle/oradata \
container-registry.oracle.com/database/enterprise:19.3.0.0
```														
Note: This container will take a while to start, around 45 minutes to 1 hour. After a successful start, the container status will be ‘healthy’

## Install Node.js x86 
1. Uninstall all versions of Node.js
2. Install Rosetta 2 if not already installed
3. Open a new terminal using Rosetta
4. Install nvm ‘curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.37.2/install.sh | bash’ in the native terminal. Source the shell profile.
5. From the Rosetta terminal, run command: ‘arch’ (should out put ‘i386’)
6. Run ‘nvm install lts/fermium’
7. Run ‘nvm use lts/fermium’
8. Run ‘node -e ‘console.log(process.arch)’’
9. Should output x64

## Install Node.js ARM
1. From native terminal run ‘arch’ command, should output ‘arm64’
2. Run: ‘nvm install stable’
3. Run: ’nvm use stable’
4. Run: ‘node -e ‘console.log(process.arch)’, should out put ‘arm64’
5. For more info and tips see guide at https://gist.github.com/LeZuse/bf838718ff2689c5fc035c5a6825a11c

## Install Oracle Instant Client
1. Download instant client from Oracle at https://www.oracle.com/database/technologies/instant-client/macos-intel-x86-downloads.html
2. Follow install instructions on the bottom of the same link as the download. NOTE: make sure you are using a Rosetta terminal for this install

## Install node-oracledb 
1. Use lts/fermium version of installed node.js
2. Run ‘npm install node-oracledb’. Note: if using TypeOrm or Knee.js, node-oracledb is included and you only need to install one of those ORM’s

Further reading:
1. https://learncodeshare.net/2019/08/27/howto-connect-your-nodejs-app-in-docker-to-your-oracle-database/