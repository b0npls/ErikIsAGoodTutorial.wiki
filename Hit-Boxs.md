I believe we agreed on three different "colliders". 
* Character box - Deteremines locatoin of character. This box does not need to be large.
* Take Damage box - Determines a spot that can take damage from enemy attacks. This will likely be the largest of the boxes.
* Give Damage box - This is for attacks the character is using. Should probably be the smallest and only active during attacks.

_You can turn objects/children "on and off" via the SetActive() method. So you can use a line like " gameObject.SetActive(false) " to have an object turn itself off_

**NOTE:** These should be **2D** colliders, which is found in physics2D.


Trigger Colliders VS Regular Colliders

So Trigger Colliders require that you check the "Trigger" box in your collider component. That means it will NOT do any physics calculations and will not "block" movement. But it still pays attention to collisions. You need a different method to deal with these types of collisions. 
OnTrigger is used rather than OnCollision

Note, after the word "OnTrigger" or "OnCollision", you need to follow it up with a "Enter", "Exit", or "Stay" and a 2D, cause we are working in 2D. Enter means the method will work when something "Enters" the box. Exit works when something "Exits" the box. And Stay works when something is "staying" in the box. Should hopefully make sense.

Now OnTrigger will only look for Trigger Colliders and OnCollision will only look for the regular physics Colliders. Chec out the Unity Documentation for more on those!

https://docs.unity3d.com/2017.3/Documentation/ScriptReference/Collider2D.html
