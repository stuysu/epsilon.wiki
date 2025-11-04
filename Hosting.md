# Hosting

**⚠️A more up-to-date version of this guide is available [here](https://github.com/stuysu/epsilon/wiki/Hosting#epsilon--database-self-hosting-for-windows-users) ⚠️**

You should probably read through this tutorial first because it teaches you how supabase works locally
- https://supabase.com/docs/guides/self-hosting/docker

It works the same locally and on the digital ocean server because we use docker, which you should be familiar with as well. It is probably appropriate to note here that you should familiarize yourself with docker containers, docker compose, volumes, etc.

Also, if you're running windows, do yourself a service and download WSL (windows linux subsystem), which allows you to run a linux operating system within your windows. It is extremely easy to set up and won't interfere with your computer at all (it is essentially just a terminal). 

We host our frontend on netlify, there is automatic deployment with some environment variables so you probably don't ever need to touch that unless you want to add environment variables to the frontend.

The backend is hosted on a DigitalOcean server, using the same Docker containers you would host locally (see next sections), but on the remote server. 

On the DO server, Supabase is stored at `/srv/supabase/supabase` (slash infront of it because it is based on the root directory). 

Then, you cd into the folder called docker and run `docker compose up -d`. -d meaning detached or else it will run in the current terminal. 

It will create a bunch of containers and that's basically it, you can access it at "https://base.stuysu.org/". If you want to stop it to close it or so you can restart the process, you type `docker compose down`. And that's it! Everything else is taken care of.

Edge functions are stored at `/srv/supabase/supabase/docker/volumes/functions`. The functions directory is a git repo that is an up to date version of the edge functions repository. We have an HTTP webhook server located at `/srv/webhook-updater` that listens for webhook push events sent from github and if it gets anything, it runs `git pull` in the functions repo. This was set up using [this](https://www.digitalocean.com/community/tutorials/how-to-use-node-js-and-github-webhooks-to-keep-remote-projects-in-sync) tutorial.

## Docker compose and .env

Before you run supabase, you'll also have to set up some environment variables and edit the docker-compose file. There will be instructions in the [epsilon-database](https://github.com/stuysu/epsilon-database) repo as to what environment variables you need. In addition to setting these environment variables in the .env file, you need to pass them into docker-compose.yml. docker-compose.yml contains the instructions to set up the docker containers for all services. For example, if you create a variable called API_KEY=BANANA in the .env file, you need to add it to the environment variables underneath supabase-edge-functions if you want that environment variable to be available when working with edge functions.

## Local Hosting

If you want to run it locally, you need to essentially set up the environment and docker containers the same exact way (the beauty of docker, it's the same on every computer).

If you didn't listen to the wiki and skipped through the very first link mentioned, I'm here to remind you again, because that is exactly how supabase is set up locally, in production, everywhere.
https://supabase.com/docs/guides/self-hosting/docker

Follow these steps. Adjust the environment and docker compose file accordingly. In addition, make sure to add the epsilon-functions repository as the remote inside of `docker/volumes/functions` so that your edge functions folder can act as a local repo for the epsilon-functions edge function repository.

### Updating
To update your Supabase instance, first take a backup of the instance (i.e. copy the `docker` folder), then `git stash` your changes (i.e. config variables), and run `git pull` to update to the latest commit. `git stash apply` to re-apply your changes, fix any merge conflicts.

Run a diff between `.env` and `.env.example` to ensure that no environment variables are missing.

Then run `docker compose up -d` once more.

## Email Services
If you wish to enable email services, add the following environment variables to the `functions:` service:
```
      NODEMAILER_EMAIL: ${NODEMAILER_EMAIL}
      NODEMAILER_FROM: ${NODEMAILER_FROM}
      NODEMAILER_PASSWORD: ${NODEMAILER_PASSWORD}
      NODEMAILER_HOST: ${NODEMAILER_HOST}
      NODEMAILER_PORT: ${NODEMAILER_PORT}
      NODEMAILER_SECURE: ${NODEMAILER_SECURE}
      SITE_URL: ${SITE_URL}
      GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID}
      GOOGLE_CLIENT_SECRET: ${GOOGLE_CLIENT_SECRET}
```

# Epsilon + Database Self-Hosting (Updated Guide)

## Step 1: Initial Supabase Installation
Install [Visual Studio Code](https://code.visualstudio.com/), [Git Bash](https://git-scm.com/), and [Docker Desktop](https://www.docker.com/products/docker-desktop/) if you haven't already. In a Git Bash terminal (which can be opened in a specific folder by right-clicking the folder and selecting "Open Git Bash here"), follow the instructions under the "General" tab of [the supabase docs](https://supabase.com/docs/guides/self-hosting/docker).

## Step 2A: Supabase Setup
Following the above Supabase guide, login to Supabase at http://localhost:8000/ and navigate to the SQL editor page. Make a copy of the [epsilon-database repository](https://github.com/stuysu/epsilon-database) and cd to it in a Git Bash terminal. Run `cat 0*.sql` and copy the output. Going back to the SQL editor page, replace everything in the SQL Query with what you just copied and click Run.

## Step 2B: Google Authentication Setup (Optional)
If you wish to enable Google Authentication so you can login with Google to your local version of Epsilon, open the `docker-compose.yml` file in `\supabase\docker` and add the following under the `environment:` section (at line 101):
```
      # Enable Google login
      GOTRUE_EXTERNAL_GOOGLE_ENABLED: ${ENABLE_GOOGLE_SIGNUP}
      GOTRUE_EXTERNAL_GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID}
      GOTRUE_EXTERNAL_GOOGLE_SECRET: ${GOOGLE_CLIENT_SECRET}
      GOTRUE_EXTERNAL_GOOGLE_REDIRECT_URI: ${AUTH_REDIRECT}
```

Before you proceed, you'll need to create a google client ID and secret. To do so, head to https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid and follow the instructions under the `Get your Google API client ID`. For `Authorized Javascript origins` use `http://localhost:3000` and for `Authorized redirect URLs` use `http://localhost:8000/auth/v1/callback`. The google client ID and secret are listed in the `Client secrets` section.

Then, in the `.env` file in `\supabase\docker` add the following at the very bottom, replacing `<YOUR CLIENT ID>` and `<YOUR CLIENT SECRET>` with the ones you got just now:
```
# Google Auth Settings
ENABLE_GOOGLE_SIGNUP=true
GOOGLE_CLIENT_ID=<YOUR CLIENT ID>
GOOGLE_CLIENT_SECRET=<YOUR CLIENT SECRET>
AUTH_REDIRECT=http://localhost:8000/auth/v1/callback
```

Next, in your local Supabase instance (https://localhost:8000 if using default settings) go to the `Table Editor` section, click on the `Users` section, and click on the green `Insert` button, then `Insert row`. Add your information, and in the `Email` section, add whatever email you wish to log in with. 

## Step 3: Linking Epsilon to Supabase
Open your copy of the [Epsilon repository](https://github.com/stuysu/epsilon) in VSCode and go to the Run and Debug tab. Click on `create a launch.json file` above the `JavaScript Debug Terminal` button and select Node.js as the debugger. Click on `Add Configuration...` in the bottom right and select `{}  Node.js: Launch via npm`. Replace the code with the following:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch via NPM",
            "request": "launch",
            "runtimeArgs": ["run", "start"],
            "runtimeExecutable": "npm",
            "skipFiles": ["<node_internals>/**"],
            "type": "node",
            "envFile": "${workspaceFolder}/.env.local"
        },
        
        {
            "type": "node",
            "request": "launch",
            "name": "Launch Program",
            "skipFiles": ["<node_internals>/**"],
            "program": "${file}",
            "outFiles": ["${workspaceFolder}/**/*.js"]
        }
    ]
}
```

After that, create a file in your repository and name it `.env.local`. Paste the following into it, replacing `<YOUR KEY HERE>` with the ANON_KEY in the `.env` file located in `\supabase\docker`:
```
REACT_APP_PUBLIC_URL=http://localhost:3000
REACT_APP_SUPABASE_URL=http://localhost:8000
REACT_APP_SUPABASE_ANON_KEY=<YOUR KEY HERE>
```

## Step 4: Running Epsilon + Supabase locally
Run `docker compose restart` in the Git Bash terminal used in [Step 1](https://github.com/stuysu/epsilon/wiki/Hosting#step-1-initial-supabase-installation) or a Git Bash terminal cd'd to the same location. Then go to the `Run` tab at the top of VSCode and select `Run Without Debugging`. It is recommended that you go to VSCode's `DEBUG CONSOLE` to view updates. If all goes well, you should be all set, and can access a locally-hosted version of Epsilon linked to your local Supabase database at http://localhost:3000 !

## Step 5: Shutting down
When you're done developing, you should safely shut down your local version of Epsilon and Supabase. To do so, first go into VSCode's `Run` tab and click `Stop Debugging`. In the Git Bash terminal used in [Step 1](https://github.com/stuysu/epsilon/wiki/Hosting#step-1-initial-supabase-installation) or a Git Bash terminal cd'd to the same location, run `docker compose down` to safely shut down Supabase. Finally, make sure to fully quit Docker Desktop (you can do this through the `Quit Docker Desktop` option upon right-clicking the Docker Desktop tray icon), which will also shut down the Docker Engine.

## Troubleshooting
* `DEBUG CONSOLE` only outputs `.\.vscode\launch.json` then stops, or syntax errors appear
In the `Run and Debug` tab of VSCode, click the arrow to the right of the run button (green triangle) and switch to Launch via NPM.
![image](https://github.com/user-attachments/assets/a73441e7-4476-404e-8c08-7c33cc88eb52)

After that, retry [Step 4](https://github.com/stuysu/epsilon/wiki/Hosting#step-4-running-epsilon-locally).