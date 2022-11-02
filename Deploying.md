Github Action workflows are used to automate deployments to both staging and production. Once a PR is merged into either the staging or master branch, a workflow is kicked out that handles deployment. You can see a log of all workflows in the [Actions](https://github.com/team-monumental/monuments-and-memorials/actions) tab.

##Steps

1. Open a pull request from development to the desired environement (staging for staging ec2 or master for prod ec2)

2. Once the pull request is merged, navigate to the [Actions](https://github.com/team-monumental/monuments-and-memorials/actions) tab.

3. On the left, select either Staging Deploy or Production Deploy
- 

4. Find the action that was initiated by your merged PR.

5. On the Jobs tab on the left, select "Deploy"

6. 

5. Deploy (replace `prod` with `preprod` for staging deployments)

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

   