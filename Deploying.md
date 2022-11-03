Github Action workflows are used to automate deployments to both staging and production. Once a PR is merged into either the staging or master branch, a workflow is kicked off that handles deployment. The [ssh-action](https://github.com/appleboy/ssh-action) workflow is used to remotely connect to the prod/staging EC2 from GitHub. A deploy script on the EC2 (deploy.sh) is remotely fired from GitHub. The script first pulls in the latest changes, then builds both the client and backend and restarts the systemctl service.

Both the staging and prod deploy workflows are located in `.github/workflows` of this repository.

You can see a log of all workflows in the [Actions](https://github.com/team-monumental/monuments-and-memorials/actions) tab.

## Deployment Steps

1. Open a pull request from development to the desired environment (staging for staging EC2 or master for prod EC2)

2. Once the pull request is merged, navigate to the [Actions](https://github.com/team-monumental/monuments-and-memorials/actions) tab.

3. On the left, select either Staging Deploy or Production Deploy 

4. Merging your PR will automatically initiate a new action - it should be shown on this page.

5. Verify that the workflow was successful (green checkmark)

6. View deployment

   * Staging:  https://3.84.240.37/
   * Production:  https://monuments.us.org/

## Troubleshooting if changes do not show

   1. SSH into the VM
      * Prod:
        ```bash
        ssh ubuntu@monuments.us.org
        ```
   
      * Preprod:
        ```bash
        ssh ubuntu@3.84.240.37
        ```

   2. Navigate into the git repository
      ```bash
      cd monuments-and-memorials
      ```

   3. Check that the PR commit was pulled
      ```bash
      git log
      ```

   4. Check that no uncommitted changes are preventing a pull
      ```bash
      git status
      ```
      If changes are present, fix with
      ```bash
      git reset --hard
      ```
      ```

   4. Check that no uncommitted changes are preventing a pull
      ```bash
      git status
      ```
      If changes are present, fix with
      ```bash
      git reset --hard
      ```

    5. If there are no apparent issues with Git, check the systemctl process
       ```sudo journalctl -u monumental.service -n 100```

   5. Rebuild and run the deployment
      1. Return to the Actions tab on GitHub
      2. Navigate back to the action that was triggered by your PR merge
      3. In the top right corner, press 'Re-run all jobs'
      4. Continue from step 5 above.

   