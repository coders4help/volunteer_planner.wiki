# Project Structure 

This document tries to give an overview about which module is supposed to contain what kind of functionality. Keep in mind: The structure of the Django project is not fixed, yet. Feel free to correct this overview in case something changed.

* _**volunteer_planner**_
  * _**accounts**_: Accounts are the actual user accounts. The midterm plan is to separate the actual user accounts (containing things like user name, mail and password hash) from the actual profile. We could then use the Django user management extension for login stuff. Any domain-specific stuff could be handled by the profiles.
  * _**api**_: currently empty
  * _**blueprint**_: Blue prints are some kind of template for shift planners. A blue print can be used to assign tasks (e.g. kitchen work) to different shifts (e.g. time slots) of the day and defining the amount of people who are needed for the task. The template can, then, be applied to different days (e.g. each Monday or for the whole week).
  * _**common**_: Common stuff like template filters and configuration loading. 
  * _**content**_: Management of flatpages. They are used for storing multilingual content in the database. Note: Translation strings and internationalisation are extensively used but flat pages are for large texts that do not change often (e.g. FAQ) but still vary in each country/language.    
  * _**google_tools**_: Google tools configuration and google maps.
  * _**locale**_: Configuration files for different languages.
  * _**news**_: News that facilities and organisations publish.
  * _**non_logged_in_area**_: All parts of the app that are accessible to a user that has not logged in.
  * _**notifications**_: Locations can publish messages. This module takes care of this.
  * _**organizations**_: Organisations, facilities and memberships in this module.
  * _**places**_: Places, areas, countries in this module.
  * _**registration_history**_: Not used any more (?).
  * _**requirements**_: Requirements contains different files listing dependencies that are needed to run the project in different environments (e.g. production or locally).
  * _**resources**_: Javascript, CSS, images,...
  * _**scheduler**_: The scheduler is the page you see after logging into the service. It lists all the locations and available jobs.
  * _**scheduletemplates**_: Manage schedule templates (i.e. shift templates that are saved such that the administrator can easily generate identical shifts on a weekly basis)
  * _**shiftmailer**_: The shiftmailer contains logic for distributing shift plans by mail. 
  * _**stats**_: (???) not used
  * _**templates**_: Contains templates that are common to all modules.
  * _**tests**_: Unit and behaviour tests.
  * _**volunteer_planner**_: The project's main module containing settings.