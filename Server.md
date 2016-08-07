# The Server

This is a RESTful HTTP(s) server and admin interface. It will be the main point where users interact with the running CI.  Jobs can be "native" shell scripts or python.

The Server's responsibilities are:

* Keeping track of job names and numbers
* Starting Jobs
    * schedules
    * ordering
* Configuration Interface 
    * setup and manage jobs and agents
* User Interface 
    * view running jobs and results
    * record links to long-term artifacts