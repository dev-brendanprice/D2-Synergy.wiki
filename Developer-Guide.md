# Developer Guide

**This guide features all the information you will need to know to contribute, like:**
* [Prerequisites](https://github.com/brendanprice2003/D2-Synergy/wiki/Contribution-Guide/_edit#prerequisites)
* [Fork Repository](https://github.com/brendanprice2003/D2-Synergy/wiki/Contribution-Guide/_edit#fork-repository)
* [Create Bungie.net Application](https://github.com/brendanprice2003/D2-Synergy/wiki/Contribution-Guide/_edit#create-bungienet-application)
* [Set-Up Workspace](https://github.com/brendanprice2003/D2-Synergy/wiki/Developer-Guide/_edit#set-up-workspace)
* Configure Development Server

## Prerequisites
* [Node.js](https://nodejs.org/en/download/) v16+
* [Git](https://git-scm.com/downloads) or [GitHub Desktop](https://desktop.github.com/) (either works)
* [Visual Studio Code](https://code.visualstudio.com/)

**Note:** _Linux, Windows, and MacOS based developers will have the same setup prerequisites/instructions_

## Fork Repository
**To make changes to D2Synergy, you will need to fork the repository, then push any changes to your fork. You can then make a pull request so that I (or someone else that's lucky enough) can review it, and merge it to the main branch.**

**You can follow the below steps as a simple how-to:**

1. Fork the repository
2. Make your changes to the code
3. Push the changes to your fork using Git or GitHub desktop
4. Submit a pull request for review

## Create Bungie.net Application
**In other words, this is getting your own API key, so that you are able to access the API and fetch player data.**

1. Navigate to [Bungie.net Developer Portal](https://www.bungie.net/en/Application)
2. Click "Create New App" and give your app a name
3. Set the OAuth Client Type to `Confidential`
4. Set the Redirect URL to `https://localhost:<portgoeshere>/user.html` (1)
5. Check all the boxes under Scope, except for `Read your Destiny 1 Vendor and Advisor information
6. Set the Origin Header to `http://localhost<portgoeshere>` (1)
7. Check the box at the bottom to agree to the ToS and then click "Create New App"

You can now see your new applications' credentials. We are going use this for [Set-Up Workspace](https://github.com/brendanprice2003/D2-Synergy/wiki/Developer-Guide/_edit#set-up-workspace)

(1) **Note:** Refer to step x of [Set-Up Workspace](https://github.com/brendanprice2003/D2-Synergy/wiki/Developer-Guide/_edit#set-up-workspace) for a port number

## Set-Up Workspace
**Setting up your workspace includes, making sure your chosen port is free, and entering Bungie.net application credentials.**
1. Open the forked repository in Visual Studio Code
2. Enter your port of choice, into `snowpack.config.js`, in the `devOptions.port` value. (default is 5500)
3. Base64 encode your client id and client secret together in the following format to get the `AUTH` `.env` variable:<br>
`Base64.encode("<clientid>:<clientsecret>")`
4. Enter the remaining corresponding values for your Bungie.net Application, into `.env`
5. Change port in the `HOME_URL` `.env` variable, to the port that you chose.
