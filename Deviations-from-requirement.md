During the development of the IAS, we sometimes deviated from the requirement defined in the ALMA memo.

# Identifier
The runningId was thought to recursively build the path of the IASIOs inside the IAS being something like `supervisorID@DasuId@ASCEID@AlarmId`.
We have found that it is better to associate the type of each item together with its identifier to have better controls at run time.
We introduced the `fullrunningId` that is an extension of the `runningId`: the example before becomes something like `(supervisorID:SUPERVISOR)@(DasuId:DASU)@(ASCEID:ASCE)@(AlarmId:IASIO)`.