# Setting up IntelliJ and Spring Boot Server
1. Download and install IntelliJ Ultimate Edition (https://www.jetbrains.com/idea/download/#section=windows)
2. Download and install Java 12 SDK (https://www.oracle.com/technetwork/java/javase/downloads/jdk12-downloads-5295953.html)
3. Open IntelliJ
4. At the splash page, click “Check out from Version Control”
    1. In the dropdown, select “Git”
    2. In the URL field, paste the link to the Git repository (https://github.com/team-monumental/monuments-and-memorials.git)
    3. Setup your location for your IntelliJ Project
    4. Click “Clone”
5. When IntelliJ asks if you want it to create an IntelliJ IDEA project for the sources, click “No”
6. On the splash page, click “Open”
    1. Navigate to where you saved your IntelliJ Project and click “Open”
7. Once the Project is open, open the “build.gradle” file
8. Within the file editor window, right-click and select “Import Gradle Project”
    1. Once you click on this, a Gradle window should open
    2. Gradle will do initial configuration to setup the Gradle project
9. Once complete, you will be able to run the application
10. Open src/main/java/com.monumental/Application.java
    1. Once you open this file, IntelliJ will tell you that the Project SDK is not defined
    2. Click “Setup SDK”
    3. A window will pop-up prompting you to select the Project SDK
    4. Select Java version 12.0.2 as downloaded earlier
    5. If necessary, allow IntelliJ index the project
11. Once complete, right-click in Application.java and click “Run”
12. This will start a local Spring/Boot Server
    1. If necessary, allow JDK access through the Firewall
13. In a web browser, navigate to “localhost:8080/api/monuments”
    1. If everything worked, you should see an empty array

# Setting up the Local Database (Installing PostgreSQL 12.1 and PostGIS 3.0)
1. Download the appropriate PostgreSQL for your system. Be sure to download version 12.1 (https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
2. During installation, the installer will prompt you for a password for the database superuser. Set this to be “password”
    1. The installer will also prompt you for what port you want to listen on. Set this to be “5432”
    2. The installer will also prompt you for what locale you want to set up. Set this to be “[Default locale]”
3. Once installation is complete, the installer will exit. Be sure to check the box to open Stack Builder once the installer closes!
4. Once Stack Builder opens, expand the “Spatial Extensions” category and check the box for “PostGIS 3.0 Bundle for PostgreSQL 12 (64 bit) v3.0.0”. Click the “Next >” button until the PostGIS download runs.
5. Once the PostGIS download completes, continue clicking the “Next >” button to run the installation.
    1. When asked by PostGIS if you would like it to register the “GDAL_DATA” environment variable for you, click “Yes”.
    2. When asked by PostGIS about restarting your PostgreSQL service to change an environment variable, click “Yes”.
    3. When asked by PostGIS if you want to enable out db rasters, click “Yes”.
    4. NOTE: You still must follow the Installing the PostGIS PostgreSQL Extension section below!
6. After the PostGIS installation completes, navigate to where you installed PostgreSQL and run the “pgAdmin 4” program. This will take you to a local tab in your web browser.
7. You will be prompted for a password for pgAdmin. Set this to be whatever you want.
8. On the landing page, under “Quick Links”, click “Add New Server”
    1. In the pop-up that appears, in the “General” tab:
        1. Enter whatever you’d like in the “Name” field
        2. Leave all other fields in this tab the same
    2. Change to the “Connection” tab:
        1. In the “Host name/address” field, enter: “localhost”
        2. In the “Port” field, enter: “5432”
        3. Leave the “Maintenance database” field alone
        4. In the “Username” field, enter “postgres”
        5. In the “Password” field, enter “password”
        6. Click the “Save” button
9. A new PostgreSQL database server will be created
10. All the work to connect our application to this local database should already be done as long as you used the names detailed above

# Installing the pg_trgm PostgreSQL Extension
1. Open the pgAdmin 4 command panel.
2. Expand the database server you wish to install pg_trgm on. Expand the database you wish to install pg_trgm on.
3. Right-click on the “Extensions” category and choose “Create… > Extension”
4. In the “Create - Extension” dialog that pops up, in the “Name” field, search for and select “pg_trgm”.
5. Click the “Save” button in the bottom-right of the dialog.

# Installing the PostGIS PostgreSQL Extension 
1. Open the pgAdmin 4 command panel.
2. Expand the database server you wish to install PostGIS on. Expand the database you wish to install PostGIS on.
3. Right-click on the “Extensions” category and choose “Create… > Extension”
4. In the “Create - Extension” dialog that pops up, in the “Name” field, search for and select “postgis”.
5. Click the “Save” button in the bottom-right of the dialog.

# Running the React Frontend
1. In a terminal, navigate into the “client” directory.
2. Run

      ```bash
      npm install
      ```

      ```bash
      npm start
      ```
3. Run the backend using the instructions above (Setting Up Spring Boot Server).
4. In a browser, navigate to “localhost:3000”.

# Adding Users and Data
1. Click the sign up button and try to sign up. It should succeed.
2. Now, connect to postgres, make yourself an admin user, and mark your email as verified.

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
4. You can get some data into your database for testing by doing a bulk create from the admin panel using one of the initial data dumps from Dr. Decker's classes. The most up to date version in the Google Drive should upload without an warnings or errors.
