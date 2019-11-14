# Check-Installer

The Check-Installer pipeline answers the question of:
 > If this PR is merged to `master`, could we build a deployable installer from it?

This checks all of the files within [BHoM_Installer](https://github.com/BHoM/BHoM_Installer) against the branch of the PR of the toolkit being checked, and ensures all repositories included within the installer are built successfully. Any problems are then identified early and able to be handled appropriately.

## Triggering the check
The Check-Installer check is a computationally intensive check, and will grow as we add more repositories to the installer as time goes on, so this check is not run every time a commit is made to a PR.

To run the check, you need to provide a comment on your PR thread containing
 > /azp run <Your_Toolkit>.CheckInstaller  

for example `/azp run BHoM_Engine.CheckInstaller`  
  
 
After a short period the Azure-Pipeline Bot will respond.  
This assumes you have named the pipeline appropriately when setting it up ([see here](https://github.com/BHoM/Test_Toolkit/wiki/Adding-CI-to-a-BHoM-Repository#setting-up-the-ci---azure-devops))