# The Cinchotron Agent

The agent is a process that will actually do most of the hard work, it provides the means for running your builds/tests/installation tasks on a computer of your choice.  You may run multiple agents for different jobs (perhaps one that sets-up docker containers, and another that runs software builds).

Most other CI systems have a similar sort of thing, jenkins has a jar file it runs on slaves that recieves commands from the master. The Cinchotron Agent is quite similar in this respect.

## The Agent's Job

All communications with the agent will be via synchronous JSON messages, these will be submitted via HTTP POST requests.  The agent will support HTTP and HTTPS (including client authentication) but initially we will concentrate on plain un-authenticated HTTP.

Agents (like the rest of Cinchotron) are pure python servers that listen on a particular TCP port (one that you will be able to choose).  You many choose many ways of starting the agent, whatever suits you best. The following are some expected/suggested ways of running it.

* Boot time init script
* Cron job
* Remote process (psexec, ssh)

The agent's main responsibilities are these:

* Run a process for your CI jobs
* Capture logs and upload them for storage
* Run health/admin processes (disk space checks, reboot, updates, cleanups)

What and when each of the indivual jobs that are run, and what logs are kept are defined by "Jobs" from the [server](Server).