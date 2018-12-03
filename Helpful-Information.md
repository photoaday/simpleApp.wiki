#### Most commands in this page were tested on Mac

### List Contents in a JAR:
Command: 
 
      $ jar tf <jar name>

Example: Below command will list all items in "myjar.jar"

      $ jar tf myjar.jar

   
### View SSH Key

      $ cat ~/.ssh/id_rsa.pub

### Copy SSH to clipboard

      $ cat ~/.ssh/id_rsa.pub | pbcopy

### View AWS Access Keys
Information on AWS credentials can be found here [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html)

     $ cat ~/.aws/credentials

##  GIT 

### Setting your GIT user name
    After running the below command, all future commits will show "totoro" as the user that made the commit.

      $ git config --global.name "totoro"

### Confirm your GIT user name

      $ git config --global.name user.name

### Command to figure out branches that are on your remote

      $ git remote show origin
      $ totoro

### Remove GIT from a project (folder)
Delete .git file used by GIT to track changes

      $ rm -rf .git


## MAC Stuff

### Access to external HD through Terminal
      
     $ cd /
     $ cd Volumnes
     $ cd ls -la (list all connected hard drives)