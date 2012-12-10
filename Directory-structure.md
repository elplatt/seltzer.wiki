The files that make up SeltzerCRM are organized as follows:

    / - root directory, license, readme, etc.
      crm/ - The root path of the web app and front-end php files
        include/ - The php files that make up the web app
          config.inc.php - The configuration file
          crm.inc.php - A central include that includes the rest of the web app
          core/ - The core module code
            sys/ - Core subsystems to be used by all modules
          member/ - The member module code
          key/ - The key module code
