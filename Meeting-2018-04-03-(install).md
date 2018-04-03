# Participants
* Alessandro Caproni ([ESO](http://www.eso.org/public/))
* Jazmine Maldonado ([Inria Chile](http://inria.cl/))
* Sebastian Fehlandt ([Inria Chile](http://inria.cl/))

# Tasks for the meeting:
* Install at PC in Alessandro's office
* Install at the OSF

# Next Steps:
* Alessandro:
  * Idea to explore Django Admin for CDB iworkmplementation or modification. We still need to maintain Hibernate compatibility anyway. Alessandro will take a look a Django documentation in the meantime.
* Inria Team:
  * We need a way to centralize logs. Inria will explore a mechanism to mount IntegratedAlarmSystemRoot/logs from an external folder (either on the local computer or in another docker container), this way all the Core services will write te logs in the same folder.
  * We need to change Kafka configuration in the Docker container
  * We need to include tests in the Jenkins jobs. Inria will update the jobs and run the tests inside the Docker containers (Eg: docker run python manage.py test)
