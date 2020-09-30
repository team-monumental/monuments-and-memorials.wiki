1. Complete [Local Setup](https://github.com/team-monumental/monuments-and-memorials/wiki/Local-Setup)

2. Checkout the version of the application you want to deploy (this should always be master)

   ```bash
   git fetch origin
   git checkout -b master origin/master 
   git pull
   ```

3. Add the VM as a git remote named `prod` for production deployments

   ```bash
   git remote add prod ubuntu@monuments.us.org:/home/ubuntu/monuments-and-memorials 
   ```

4. Add the staging VM as a git remote named `preprod` for staging deployments

   ```bash
   git remote add preprod ubuntu@52.23.205.95:/home/ubuntu/monuments-and-memorials 
   ```

5. Deploy (replace `prod` with `preprod` for staging deployments)

   ```bash
   git push prod master 
   ```

   1. If you're pushing from a branch other than master,

      ```bash
      git push prod my-branch:master
      ```

      Please note that if you do this, you will need to force push in the future to get the branch back to the real state of master. Because we don't use a bare repository on the server, you may end up needing to SSH into the server and manually fix up the git repository later if you end up pushing this way.

6. View deployment

   * Staging:  https://ec2-52-23-205-95.compute-1.amazonaws.com:443
   * Production:  https://monuments.us.org/

7. Troubleshooting if changes do not show

   1. SSH into the VM
      * Prod:
        ```bash
        ssh ubuntu@monuments.us.org
        ```
   
      * Preprod:
        ```bash
        ssh ubuntu@52.23.205.95
        ```
   2. Navigate into the git repository
      ```bash
      cd monuments-and-memorials
      ```
   3. Check that all commits were pushed
      ```bash
      git log
      ```
      If not, fix by pushing again
   4. Check that no uncommitted changes are overriding your commits
      ```bash
      git status
      ```
      If changes are present, fix with
      ```bash
      git reset --hard
      ```
   5. Rebuild and run the deployment
      ```bash
      cd .git
      ./hooks/post-receive
      ```

   