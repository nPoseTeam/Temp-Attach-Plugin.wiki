* This method DOES NOT require the use of the relay script.
* This method works well for SATMSG and NOTSATMSG implementations.
* This method DOES use a different arb number.

In this method we will need to know the name of the temp attach item we want to attach and the key for the AV since it is possible to do multiple seats with different items to be attached.  So rather than supply the seat number, we need to supply the temp attach item name and the %AVKEY% to grab the sitter's key.
    
###  On Demand Method:

This method can be used to allow anyone to temp attach an item to their AV (seated or standing).
Simply build a BTN card to rez the temp attach item and include a LINKMSG line to request the permissions and attach once permissions are granted.

    `PROP|Male Create Glasses|<0,0,1.5>|<0,0,0>`

    `LINKMSG|-6002|Male Create Glasses=attach/17|%AVKEY%`
    
Create a second BTN card to detach the item:

    `LINKMSG|-6002|Male Create Glasses=detach/17|%AVKEY%`
    
**If this is the only card and shared by several sitters, it is possible that multiple sitters can rez multiple temp attach objects at the same time, all rezzed objects will attach to the first to accept permissions.  It is recommended that a card be put in with [button permissions](https://github.com/HowardBaxton/nPose-V2/wiki/Button-Permissions) and use objects with different names to get around this issue.**

### SATMSG/NOTSATMSG Method:
    
The first line in our notecard is the ANIM line for seat1:

    `ANIM|meditation|<-0.8,0,0.8>|<0,0,0>`
    
We still have to rez the prop.  To hold off rezzing the prop until someone sits, we can make a BTN card to do the rezzing and call that card within a SATMSG as follows:

    `SATMSG|207|BTN::Attach|%AVKEY%|1`

Contents of BTN::Attach should be a line to rez the temp attach object as a PROP, and a second line to do the attach command:

**Due to the way nPose 2.0 handles reading cards, it is important to put the prop rez and attach command in this same card.  We used to be able to use a second SATMSG line in the original card, that will not work any longer.**

    `PROP|Male Create Glasses|<0,0,.5>|<0,0,0>`

    `LINKMSG|-6002|Male Create Glasses=attach/17|%AVKEY%`
    
We can also setup something that will happen when the AV seated in seat1 is no longer seated there or another pose is selected from the menu.  To detach the item when the AV stands or moves from this seat add the following line next:

    `NOTSATMSG|-6002|Male Create Glasses=detach/17|%AVKEY%`
    
We can now add a second seat with all associated lines such as follows:

    `ANIM|meditation|<0.8,0,0.8>|<0,0,180>`

For a complete list of the attach points and the integer associated with each point, look at the following web link: (http://wiki.secondlife.com/wiki/LlAttachToAvatarTemp)
