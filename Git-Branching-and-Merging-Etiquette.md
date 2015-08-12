##master

The develop branch is for general development.
Don't break the build. Test experimental features in separate branches.

##(featureName)

Create a feature branch for each feature - specifying the feature name.
Feature is merged into master branch when complete. Follow instructions bellow on how to merge with master.

### In order to insure that the master branch is always stable follow these steps:

1. Commit all your changes on your feature branch
2. Checkout to master 
3. Pull on master to ensure that it is up to date
4. Checkout to your feature branch
5. Merge master into your feature branch
6. Make sure that your feature branch is now still working, if not resolve conflicts and fix any stability, running issues
7. Commit the merge on your feature branch
8. Push the changes up on to github
9. On github.com create a pull request with master and your feature branch