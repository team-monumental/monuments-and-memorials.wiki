# Setting up IntelliJ and Spring Boot Server (Windows)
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

# Setting up the Local Database (Installing PostgreSQL 12.1 and PostGIS 3.0) [Windows]
Download the appropriate PostgreSQL for your system. Be sure to download version 12.1 (https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
During installation, the installer will prompt you for a password for the database superuser. Set this to be “password”
The installer will also prompt you for what port you want to listen on. Set this to be “5432”
The installer will also prompt you for what locale you want to set up. Set this to be “[Default locale]”
Once installation is complete, the installer will exit. Be sure to check the box to open Stack Builder once the installer closes!
Once Stack Builder opens, expand the “Spatial Extensions” category and check the box for “PostGIS 3.0 Bundle for PostgreSQL 12 (64 bit) v3.0.0”. Click the “Next >” button until the PostGIS download runs.
Once the PostGIS download completes, continue clicking the “Next >” button to run the installation.
When asked by PostGIS if you would like it to register the “GDAL_DATA” environment variable for you, click “Yes”.
When asked by PostGIS about restarting your PostgreSQL service to change an environment variable, click “Yes”.
When asked by PostGIS if you want to enable out db rasters, click “Yes”.
NOTE: You still must follow the Installing the PostGIS PostgreSQL Extension section below!
After the PostGIS installation completes, navigate to where you installed PostgreSQL and run the “pgAdmin 4” program. This will take you to a local tab in your web browser.
You will be prompted for a password for pgAdmin. Set this to be whatever you want.
On the landing page, under “Quick Links”, click “Add New Server”
In the pop-up that appears, in the “General” tab:
Enter whatever you’d like in the “Name” field
Leave all other fields in this tab the same
Change to the “Connection” tab:
In the “Host name/address” field, enter: “localhost”
In the “Port” field, enter: “5432”
Leave the “Maintenance database” field alone
In the “Username” field, enter “postgres”
In the “Password” field, enter “password”
Click the “Save” button
A new PostgreSQL database server will be created
All the work to connect our application to this local database should already be done as long as you used the names detailed above
Installing the pg_trgm PostgreSQL Extension
Open the pgAdmin 4 command panel.
Expand the database server you wish to install pg_trgm on. Expand the database you wish to install pg_trgm on.
Right-click on the “Extensions” category and choose “Create… > Extension”
In the “Create - Extension” dialog that pops up, in the “Name” field, search for and select “pg_trgm”.
Click the “Save” button in the bottom-right of the dialog.
Installing the PostGIS PostgreSQL Extension 
Open the pgAdmin 4 command panel.
Expand the database server you wish to install PostGIS on. Expand the database you wish to install PostGIS on.
Right-click on the “Extensions” category and choose “Create… > Extension”
In the “Create - Extension” dialog that pops up, in the “Name” field, search for and select “postgis”.
Click the “Save” button in the bottom-right of the dialog.
Running the React Frontend
In a terminal, navigate into the “client” directory.
Run “npm install”.
Run “npm start”.
Run the backend using the instructions above.
In a browser, navigate to “localhost:3000”.

