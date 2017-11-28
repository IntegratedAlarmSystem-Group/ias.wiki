# Participants
- Maximiliano Olivares (Inria Chile)
- Jazmine Maldonado (Inria Chile)
- Filippo Fagioli (ASTRI/CTA)

# Topics to discuss
- Tasks of the past week
  * progress of the investigation about getting alarms from the core
  * Ale: see below
  * Filippo: any further work from your side? Anything about CTA/ESO collaboration that could be useful to know?
  * Grazia asked to talk with Emilio. Any progress? I was expecting an email from her with the topic he wish to discuss with him (no hurry)
    * For personal reasons, Grazia was not able to coordinate this before, but she will send an email soon.
  * Planned holidays jan/feb?
    * To be defined this week to be commented on the next meeting.
- Next steps

# Ale´s worklog
* CTA/ESO meeting: Filippo attended and could report about that. 
  * Filippo will attend the IAS weekly meeting for the time being.
  * Gino will make a presentation of the alarm system at the next CTA Project Committee next week
* DASU development
  * The DASU runs producing the output when a set of inputs arrive (it means that the inputs are routed to the ASCEs that run their TFs; ouput of ASCEs is propgated between other ASCEs running in the DASU and finally the output of the DASU is produced)
  * tested against producers and listeners developed ad-hoc i.e. not yet listening and sending data to the BSDB
  * found (and fixed) a bug getting the transfer functions from the JSON CDB
* There will probably be a design review around march or so (but we want to keep it as light and easy as possible)
* Ale´s flight to SCO booked 31/12/2017: I will be there the first week of january

# Inria Chile´s worklog
* New option to receive message of the core using websockets. Currently evaluating an implementation using jetty.
* This option would replace the alternative about using a wrapper on a java class.

# Planned week tasks:
- Ale to continue with the DASU
- Experiments to compare options 2 and the new option (send messages from a Java class to the webserver using websockets) to get Alarms form the Core. Aiming towards the final implementation and write the conclusion in the wiki page : [[Options to get Alarms from IAS Core]]
 
# Next meeting
Monday 4th of December at 16:00 Germany - 12:00 Chile