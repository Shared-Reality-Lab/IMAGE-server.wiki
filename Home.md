# Practical notes on server use

We're using bach.cim.mcgill.ca for our development/test server. Notes:

* Jeremy can create you an account on bach. You'll need to be in the atp group to access the /var/atp directory, which contains the persistent content for our docker containers.
* If you need to work with Docker, you'll also need to ask to be a member of the docker group. However, be very careful with docker, since bach hosts multiple other services, including the wiki.canhaptics.ca site, and multiple other SRL projects. Run "glances" to see the status of all the containers.
* For Docker questions, ask Jeff or Juliette.
* For machine learning, bach has an NVIDIA graphics card.
* There is currently no backup of the data on bach, so make sure you have everything elsewhere, and deploy it onto bach, e.g., pull it from git to update the server.
