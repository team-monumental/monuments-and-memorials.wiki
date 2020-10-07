1. Set up SSH keys with the VM

   1. It's important to note that there's a number of ways to go about doing this depending on your operating system/SSH client. This example will use regular unix SSH commands. If you're using PUTTY for example, you will need to look into how to do this stuff via PUTTY.

   2. Download the default private key for the VM, which is provided in the [#setup](https://app.slack.com/client/TMU604V63/C011H12GV7F) slack channel

   3. Create your own SSH key if you don't already have one

      ```bash
      ssh-keygen
      ```

   4. Because the `ubuntu` user does not allow password authentication, you cannot use `ssh-copy-id`. One way to add your public key is to connect with the provided private key and then add your public key to `~/.ssh/authorized_keys`. You can do this quickly through SSH, for example:

      ```bash
      cat ~/.ssh/id_rsa.pub | ssh ubuntu@monuments.us.org -i monuments.pem "cat >> ~/.ssh/authorized_keys"
      ```

   5. You can now delete `monuments.pem` from your local system. I recommend every user have their own private/public key to make access management easier. If you want to revoke access to a user you should create a new public/private key to take the place of `monuments.pem`, remove the first public key from `~/.ssh/authorized_keys` and replace it with the new key you've created. Then remove the individual users' public keys from `~/.ssh/authorized_keys`. This is obviously not ideal, so you could go about setting up individual admin users for each user and deleting them as necessary.

2. Install Postgres. At the time of writing this we're using Postgres 12.1 for both client and server. There are many ways to install Postgres depending on operating system so I won't go into detail here. For Linux, you can see instructions in the [VM setup guide](https://github.com/team-monumental/monuments-and-memorials/blob/master/docs/vm-setup.md). You will probably also want to install [pgAdmin](https://www.pgadmin.org/) if not already included in your install if you want a visual Postgres client.

   1. Once installed, you need to do some configuration. You will first need to connect to the default postgres user. This can be tricky depending on operating system because some Unix installs expect you to make an actual `postgres` system user and connect using that. You can change this behavior by following [this guide](https://www.liquidweb.com/kb/change-postgresql-authentication-method-from-ident-to-md5/).

   2. Once connected, change the password to `password`. Yep, really, `password`. Our hibernate config is shared by everyone, so it needs to be something basic like password.

      ```plsql
      \passwd
      ```

   3. By default, your postgres server should have the `postgres` database created, but if it doesn't you'd have to create it yourself

      ```plsql
      CREATE DATABASE postgres;
      ```

   4. To verify that everything is working correctly, disconnect from postgres

      ```plsql
      \q
      ```

      Then connect again

      ```bash
      psql postgres postgres
      ```

      You should be prompted for a password, and you should enter `password`. At this point if you're at the SQL prompt, you've done everything correctly.

   5. Next, you need to install two extensions, `pgtrgm` and `postgis`. Depending on how you installed postgres, these may already be available to you. In pgAdmin, right click the extensions tab and create a new one. Search for these two extensions and add them if they're available. If they're not available, you need to install them to your postgres server. This will vary depending on your operating system and how you installed postgres. Generally `pgtrgm` is always included, so for `postgis` instructions try https://postgis.net/install/

3. Clone the repository

   1. If you're using IntelliJ IDEA, create a new `Project from Version Control` using https://github.com/team-monumental/monuments-and-memorials.git. Once the project is created, there are a couple setup steps

      1. Make sure the Gradle project is imported into IntelliJ automatically. If it is, you will see a Gradle tab somewhere (probably the right side of the editor). If not, you may need to open `build.gradle` and try to get IntelliJ to pick up on it. Once it's imported as a Gradle project, it should either grab the dependencies automatically or you can run the build and it should pull them in.

      2. Open `Application.java` and you should be able to run the file. Do so and make sure the server starts without error. You may see some exceptions in the startup log, including one related to sending emails. You can ignore that exception as that's intended, as you don't want to accidentally be sending emails.

      3. Create a file in `/client` called `.env`. In this file, you can configure your API keys provided in the [#setup](https://app.slack.com/client/TMU604V63/C011H12GV7F) slack channel. This is intentionally not included in this repository because it's a public repository and this file is full of secrets!

      4. Open `package.json` and run the install when IntelliJ asks. If it doesn't ask you may need to run it manually

         ```bash
         cd client
         npm install
         ```

         Then, run the `start` script and in a few seconds a tab should open in your browser automatically at `localhost:3000`

   2. Otherwise, clone the repo as normal and set it up in your editor

      ```bash
      git clone https://github.com/team-monumental/monuments-and-memorials.git
      ```

      1. Run the Gradle build. This should download all the dependencies.

         ```bash
         ./gradlew build
         ```

      2. Start the server

         ```bash
         java -jar build/libs/monuments-and-memorials-0.0.1-SNAPSHOT.jar
         ```

      3. Run the npm install and start the React server.

         ```bash
         cd client
         npm install
         npm start
         ```

      4. Go to http://localhost:3000 if a browser tab does not open automatically

4. Verify that everything's working

   1. At http://localhost:3000, click around and make sure the UI looks the same as https://monuments.us.org/ (without any data).

   2. Click the sign up button and try to sign up. It should succeed. Now, connect to postgres, make yourself an admin user, and mark your email as verified.

      ```bash
      psql postgres postgres
      ```

      ```plsql
      UPDATE "user" SET role = 'ADMIN' RETURNING *;
      ```

      ```plsql
      UPDATE "user" SET is_email_verified = true RETURNING *;
      ```

      You should see information about the user you just created returned.

   3. In your browser, log out and log back in. You should now be able to access the admin panel.

5. You can get some data into your database for testing by doing a bulk create from the admin panel using one of the initial data dumps from Dr. Decker's classes. The most up to date version in the Google Drive should upload without an warnings or errors.