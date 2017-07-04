## About Rultor

Rultor supports three things: deploy, release and merge. 
Deploy is for deploying to the server e.g. one click deploy to Heroku  
Release is if you want to release to RubyGems or MavenCentral etc  
Merge is to merge the PR.  

For each command, we can write the script for Rultor to execute. Rultor does not support any custom commands.  
Few other commands supported by Rultor are status, stop, hello and one or two more.

Rultor takes commands through Github tickets. You have to add Rultor as a collaborator in the repository so that it can perform the actions.  
Every command to Rultor should start with @rultor followed by the command, e.g. @rultor please start deploy

Rultor starts individual docker for every command given to him and performs the script along with its basic functionality i.e. if merge is given Rultor will try to merge the branch into master after execution of the script.

## Access to Rultor

Rultor needs access to Github repository and Heroku account to perform various operations.  
Rultor can access the repository and Heroku using SSH keys. We have to give private SSH key to Rultor and deploy public SSH key to Heroku and Github.

We have to provide the private key to Rultor in a way that it is not accessible to any one else.  
So I have created a private repository on Github which contains those keys. (https://github.com/tannakartikey/currents_private)

You will have to add currents.heroku.pub to https://github.com/ajc113/currents and http://currents.heroku.com.  
You can do so by going into settings/account options and then visiting SSH Keys tab.

Rultor already knows how to access keys from the private repository and use it.

## How Rultor is configured for Currents
Rultor is configured to use the custom [Docker image](https://hub.docker.com/r/tannakartikey/currents) created for Currents. More info about the container can be found out in [Docker Image](#docker-image) section.  
Before performing any operation(merge, deploy, release) Rultor is configured to run the tests on the Docker container.  
Any non-zero outputs stops the script execution.  

### Release
Release command will deploy the code to the production environment along with generating a release on Github.  
Release command requires tag to be given to perform the operation i.e. @rultor release pls, tag is `1.0.0`

You can check out working example for this on my fork: https://github.com/tannakartikey/currents/issues/11  
You can check out the release `1.0.0` on my fork https://github.com/tannakartikey/currents/releases/tag/1.0.0

Please note that tag has to be written with backquote in Github ticket i.e. `1.0.0` and not 1.0.0

### Deployment
Rultor will deploy the current `master` branch on the staging with this command.  
Rultor does not accept any other arguments so deployment of any other branch has to be done manually.

### Merge
Merge command will merge the PR into master branch.  
You can check out live example here: https://github.com/tannakartikey/currents/pull/12  
Rultor merged `tannakartikey:develop` into `tannakartikey:master`  

## Docker Image
A custom [Docker image](https://hub.docker.com/r/tannakartikey/currents) has been created for Currents.  
The source code can be found in [Dockerfile](ajc113/currents/blog/master/Dockerfile).

The image is hosted on Docker Hub and automated build is setup for the image.  
Everytime the repository [tannakartikey/currents](https://github.com/tannakartikey/currents) will get a push, a new build will be triggered for the Currents image.

Currents image will also use the Gemfile of the [Currents repo](https://github.com/ajc113/currents) to install the gems while building the image.  
Because of this Rultor can execute commands faster. Rultor also executes `bundle` command again while performing the operation so that no package is left which might have been added from another branch.

