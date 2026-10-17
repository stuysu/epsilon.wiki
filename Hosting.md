# Remote Hosting

> [!NOTE]
> You can find the self-hosting guide [here](https://github.com/stuysu/epsilon/wiki/Hosting#epsilon--database-self-hosting)

[Supabase](https://supabase.com/docs/guides/self-hosting/docker) works the same locally and on the digital ocean server because we use docker to self-host our database.
> [!TIP]
> Recommended skills: docker containers, docker compose, volumes, etc.

We host our frontend on Netlify, there is automatic deployment with some environment variables so you probably don't ever need to touch that unless you want to add environment variables to the frontend.

The backend is hosted on a DigitalOcean (DO) server, using the same Docker containers you would host locally (see next sections), but on a remote server.

On the DO server, Supabase is stored at `/srv/supabase/supabase` (slash in front of it because it is based on the root directory). 

**Starting Supabase:** CD into the folder called docker and run `docker compose up -d`. -d meaning detached or else it will run in the current terminal. It will create a bunch of containers. If all goes well, you can access Supabase at "https://base.stuysu.org/".

**Stopping Supabase:** If you want to stop it, type `docker compose down`.

Edge functions are stored at `/srv/supabase/supabase/docker/volumes/functions`. The functions directory is a git repo that is an up to date version of the edge functions repository. We have an HTTP webhook server located at `/srv/webhook-updater` that listens for webhook push events sent from github and if it gets anything, it runs `git pull` in the functions repo. This was set up using [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-use-node-js-and-github-webhooks-to-keep-remote-projects-in-sync).

## Docker compose and .env

Before you run supabase, you'll also have to set up some environment variables and edit the docker-compose file. There will be instructions in the [epsilon-database](https://github.com/stuysu/epsilon-database) repo as to what environment variables you need. In addition to setting these environment variables in the .env file, you need to pass them into docker-compose.yml. docker-compose.yml contains the instructions to set up the docker containers for all services. For example, if you create a variable called API_KEY=BANANA in the .env file, you need to add it to the environment variables underneath supabase-edge-functions if you want that environment variable to be available when working with edge functions.

## Updating
To update your Supabase instance, first take a backup of the instance (i.e. copy the `docker` folder), then `git stash` your changes (i.e. config variables), and run `git pull` to update to the latest commit. `git stash apply` to re-apply your changes, fix any merge conflicts.

Run a diff between `.env` and `.env.example` to ensure that no environment variables are missing.

To update edge functions, navigate to `supabase/docker/volumes/functions` in a git bash terminal and run `git pull`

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

# Epsilon + Database Self-Hosting

## Step 1: Initial Supabase Installation
Install [VS Code](https://code.visualstudio.com/), [Git](https://git-scm.com/), and [Docker Desktop](https://www.docker.com/products/docker-desktop/) if you haven't already.

In a terminal with support for Git commands (preferably Git Bash on Windows) (which can be checked via `git version`), navigate to your preferred directory and run `git clone --depth 1 --branch self-hosted/v0.8.3 https://github.com/supabase/supabase`.

Navigate to `supabase/docker` and rename `.env.example` to `.env`.

> [!TIP]
> For accessing your local Supabase instance, the default username is `supabase` and the password is `this_password_is_insecure_and_should_be_updated`
> If you want to change this **and you haven't started the database yet for the first time**, edit the `DASHBOARD_PASSWORD` field in the `.env` file you renamed to something **other than the set username**.

Back in your terminal, cd to `volumes/functions` and run the following commands (one at a time):
```
git init .

git remote add origin https://github.com/stuysu/epsilon-functions.git

git fetch origin

git checkout master --force
```

Run `cd ../../` (or `..\..\` if on Windows CMD) and run `docker compose pull`. Then run `docker compose up -d` to start up the database.
> [!WARNING]
> During this part, you should be navigated to the directory `supabase/docker` and have Docker Desktop/Docker Engine running (not paused or stopped)

## Step 2A: Supabase Setup
Login to Supabase at http://localhost:8000/ and navigate to the SQL editor page.

Replace everything in the SQL Query with the following, then click Run.
```sql
CREATE OR REPLACE FUNCTION public.jwt()
RETURNS jsonb
LANGUAGE sql
STABLE
AS $$
  SELECT auth.jwt()::jsonb;
$$;
```

In a different directory that is not in `supabase` (e.g. Downloads), clone the [epsilon-database repository](https://github.com/stuysu/epsilon-database) and cd to it in a terminal (preferably Git Bash on Windows). Run `cat 0*.sql` and copy the output. Going back to the SQL editor page, replace everything in the SQL Query with what you just copied and click `Run without RLS`.
> [!NOTE]
> By this point, `supabase/docker/volumes/functions` should be a clone of the [epsilon-functions repository](https://github.com/stuysu/epsilon-functions). This means that if you cd to this path in a git bash terminal, you should be able to run `git pull`.

## Step 2B: Google Authentication Setup
If you wish to enable Google Authentication so you can login with Google to your local version of Epsilon, open the `docker-compose.yml` file in `/supabase/docker` and add the following under the `environment:` section of the `auth` container (around line 130 as of 10/16/26, don't forget to save the file once you are done editing it):
```
      # Enable Google login
      GOTRUE_EXTERNAL_GOOGLE_ENABLED: ${ENABLE_GOOGLE_SIGNUP}
      GOTRUE_EXTERNAL_GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID}
      GOTRUE_EXTERNAL_GOOGLE_SECRET: ${GOOGLE_CLIENT_SECRET}
      GOTRUE_EXTERNAL_GOOGLE_REDIRECT_URI: ${AUTH_REDIRECT}
```

You'll also need to create a google client ID and secret. To do so, head to https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid and follow the instructions under the `Get your Google API client ID`. For `Authorized Javascript origins` use `http://localhost:3000` and for `Authorized redirect URLs` use `http://localhost:8000/auth/v1/callback`. The google client ID and secret are listed in the `Client secrets` section.

Then, in the `.env` file in `\supabase\docker` add the following at the very bottom, replacing `<YOUR CLIENT ID>` and `<YOUR CLIENT SECRET>` with the ones you got just now (don't forget to save the file once you are done editing it):
```
# Google Auth Settings
ENABLE_GOOGLE_SIGNUP=true
GOOGLE_CLIENT_ID=<YOUR CLIENT ID>
GOOGLE_CLIENT_SECRET=<YOUR CLIENT SECRET>
AUTH_REDIRECT=http://localhost:8000/auth/v1/callback
```

Restart Supabase by running `docker compose down && docker compose up -d` in the terminal that is cd-ed to `supabase/docker`.

Next, in your local Supabase instance (http://localhost:8000 if using default settings) go to the `Table Editor` section, click on the `users` table, and click on the green `Insert` button, then `Insert row`. Add `first_name` and `last_name`, and in the `Email` section, add whatever email you wish to log in with. 

**To get Epsilon admin access:** Add yourself as `ADMIN` in the `permissions` table, adding your corresponding `user_id`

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
Run `docker compose down && docker compose up -d` in the terminal used in [Step 1](https://github.com/stuysu/epsilon/wiki/Hosting#step-1-initial-supabase-installation) or a Git Bash terminal cd'd to the same location. Then go to the `Run` tab at the top of VSCode and select `Run Without Debugging`. It is recommended that you go to VSCode's `DEBUG CONSOLE` to view updates, which will take a while (upwards of a couple minutes for any output, after a while you should see `Starting the development server...` followed by `webpack compiled with X warnings` and `No issues found.`). If all goes well, you should be all set, and can access a locally-hosted version of Epsilon linked to your local Supabase database at http://localhost:3000 !

## Step 5: Shutting down
When you're done developing, you should safely shut down your local version of Epsilon and Supabase. To do so, first go into VSCode's `Run` tab and click `Stop Debugging`. In the terminal used in [Step 1](https://github.com/stuysu/epsilon/wiki/Hosting#step-1-initial-supabase-installation) or a Git Bash terminal cd'd to the same location, run `docker compose down` to safely shut down Supabase. Finally, make sure to fully quit Docker Desktop (you can do this through the `Quit Docker Desktop` option upon right-clicking the Docker Desktop tray icon), which will also shut down the Docker Engine.

## Troubleshooting
* `DEBUG CONSOLE` only outputs `.\.vscode\launch.json` then stops, or syntax errors appear
In the `Run and Debug` tab of VSCode, click the arrow to the right of the run button (green triangle) and switch to Launch via NPM.
![image](https://github.com/user-attachments/assets/a73441e7-4476-404e-8c08-7c33cc88eb52)

After that, retry [Step 4](https://github.com/stuysu/epsilon/wiki/Hosting#step-4-running-epsilon-locally).