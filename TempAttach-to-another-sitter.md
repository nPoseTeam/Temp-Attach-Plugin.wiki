This method requires the additional script within the main nPose build (nPose TempAttach Relay).  There just isn't any other place within nPose that is generating the information required to make this work so had to include this relay script.

* Use a BTN notecard for this task.
* Rez the temp attach prop containing the temp attach script (nPose TempAttach object).

      `PROP|Male Create Glasses|<0,0,1.5>|<0,0,0>`

* Issue the command to prompt for the temp attach permissions and temp attach.
 
      `LINKMSG|-6001|1/attach/17|%AVKEY%`

This will offer the AV seated in seat1 the option to accept the temp attach permissions.  Once permissions are given, the temp attach object will attach to the attach point "17" on the seated AV.  If no sitter is seated in seat1 the temp attach object will die after 60 seconds.

For a complete list of the attach points and the integer associated with each point, look at the following web link:  (http://wiki.secondlife.com/wiki/LlAttachToAvatarTemp)
 
To remove the temp attached object from the seated AV, issue the following link message in a different BTN notecard:

    `LINKMSG|-6001|1/detach/17|%AVKEY%`
nPose does not attempt to detach these temp attach objects after the AV is no longer seated.


Optional feature:

It is possible to "start" a layered animation using this method.  Simply add the command and the anim name at the end of the line as follows:

        `LINKMSG|-6001|1/attach/17/start/ScratchMyHead|%AVKEY%`
        
As well it is also possible to stop the layered animation using this method when detaching the temp attach object as follows:

        `LINKMSG|-6001|1/detach/17/stop/ScratchMyHead|%AVKEY%`