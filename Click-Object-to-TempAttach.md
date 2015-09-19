There is a situation where a build may need to rez a prop and when clicked, will temp attach.  And act as if it were a prop, so if not clicked to temp attach will die as a normal prop would.

A prop in quiet mode would work nicely for this functionality.  As well a special temp attach function is needed where this object will stay in-world longer than normal temp attach items would.
* Syntax can be found here for the [quiet mode](https://github.com/HowardBaxton/Prop-Plugin/wiki/Mode-'quiet').
* Syntax can be found here for the [prop](https://github.com/HowardBaxton/nPose-V2/wiki/NC-Contents#prop).

The steps to make this object are as follows:

1. Place both the [nPose Prop Plugin](https://github.com/HowardBaxton/Prop-Plugin/blob/master/Prop%20Plugin.lsl) and the [Click Object for TempAttach](https://github.com/HowardBaxton/Temp-Attach-Plugin/blob/master/nPose%20Click%20to%20Attach.lsl) plugin into the object to become the temp attach item.
2. Set the [attach point](http://wiki.secondlife.com/wiki/LlAttachToAvatarTemp) in the description field of the object.
3. Take back into inventory and attach the object to the intended attach point and adjust to suit.
4. Detach the object and place the object into the contents of the prim where the nPose Core script resides.
5. Rez the object as a prop.

The object will now act as a prop and will present the Avatar who clicks this object with a permissions dialog to temp attach it to your Avatar.

