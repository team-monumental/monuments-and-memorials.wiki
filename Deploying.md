1. Complete [Local Setup](https://github.com/team-monumental/monuments-and-memorials/wiki/Local-Setup)

2. Checkout the version of the application you want to deploy (this should always be master)

   ```bash
   git fetch origin
   git checkout -b master origin/master 
   git pull
   ```

3. Add the VM as a git remote named `deploy`

   ```bash
   git remote add deploy ubuntu@monuments.us.org:/home/monumental/monuments-and-memorials 
   ```

4. Deploy

   ```bash
   git push deploy master 
   ```

   1. If you're pushing from a branch other than master,

      ```bash
      git push deploy my-branch:master
      ```

      Please note that if you do this, you will need to force push in the future to get the branch back to the real state of master. Because we don't use a bare repository on the server, you may end up needing to SSH into the server and manually fix up the git repository later if you end up pushing this way.