# SonarQube Setup

Instructions for setting up a local SonarQube server and running code analysis. For those who were part of the reAct
308/309 project, you might have some of the configuration already, just overwrite it and start from scratch.

## 1. Download SonarQube 6.7.1

[download link for SonarQube 6.7.1](https://sonarsource.bintray.com/Distribution/sonarqube/sonarqube-6.7.1.zip)

This is the latest stable version of SonarQube, and supports TypeScript by default! Download this file to `~/etc/`
and unzip it, you will now have `/Users/[yourname]/etc/sonarqube-6.7.1/`

## 2. Download Sonar Scanner 3.0.3

[download link for Sonar Scanner 3.0.3](https://sonarsource.bintray.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-3.0.3.778-macosx.zip)

This is the tool that you will use to communicate with the server to analyze MyCRT. Similarly, download to `~/etc/`
and unzip it, you will now have `/Users/[yourname]/etc/sonar-scanner-3.0.3.778-macosx/`

## 3. Update the `Path` environment variable

This can be done by adding the following lines to your `~/.bash_profile` or `~/.bashrc` (whichever one you are using).
This lets you execute the scripts in the next steps.

```bash
export SONARQUBE_DIR="/Users/$(whoami)/etc/sonarqube-6.7.1/bin/macosx-universal-64"
export SONAR_SCAN_DIR="/Users/$(whoami)/etc/sonar-scanner-3.0.3.778-macosx"
```

In order for these changes to take effect, you need to open a new terminal window.

## 4. Start the SonarQube Server

`cd` to the mycrt repository root directory and run `./sonar_server.sh`. Then, go to
[localhost:9000](http://localhost:9000/). The server takes a couple minutes to start up, so just keep refreshing until
it shows.

### First Time SonarQube Configuration

#### Update the TypeScript Plugin

Log in to SonarQube (username=admin,
password=admin), go to the "Administration" tab, then the "Marketplace" tab, and scroll down until you see the
SonarTS language plugin. If there is an "update" button on the right, click it.

#### Set A Strict Quality Profile

Once the project has been run (and shows in the UI), click on the project, click "Administration" > "Quality Profiles",
and change the TypeScript setting to "Sonar way recommended".

## 5. Analyze MyCRT

Run `./sonar_scan.sh`. Once this is done, refresh the webpage and view the results! You can run this script as long
as the server is running.
