# DASU overview
The task of the Distributed Alarm System Unit is:
* read the configuration from the CDB to know which ASCEs to activate and for each ASCE
    * get the list of its inputs and the output it produces
    * generate the topology of the connection between ASCEs to know how to propagate IAS values
* instantiate the ASCEs (as the configuration has been already read by the DASU, it seems good to pass it to the ASCEs instead of accessing the CDB twice with the same query)
* start the loop to get values from the BSDB
    * route messages to the ASCEs
    * send the produced values to the BSDB