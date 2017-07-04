## About Rultor:

Rultor supports three things. Deploy, release and merge.
Deploy is for deploying to the server e.g. One command deploy to Heroku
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

Rultor does not support deployment to multiple environments by default. So I have implemented scripts in such a way that deploy will deploy to our staging environment.
And release will deploy to our production.

### Release
We have to give tag along with release command e.g. @rultor release pls, tag is `1.0.0`
You can check out this live on my fork: https://github.com/tannakartikey/currents/issues/11
Please note that tag has to be written with backquote in Github ticket i.e. `1.0.0` and not 1.0.0

Rultor will release a version on our Repo with proper release information if this command succeeds. 
You can check out the release `1.0.0` on my fork https://github.com/tannakartikey/currents/releases/tag/1.0.0

Rultor will also deploy the release to the production environment.

### Deployment
Deploy command does not need any arguments. Rultor will deploy to staging environment by default.

### Merge
Merge also does not require any argument. Merge command will merge the PR into master branch.
You can check out live example here: https://github.com/tannakartikey/currents/pull/12
Rultor merged `tannakartikey:develop` into `tannakartikey:master`
