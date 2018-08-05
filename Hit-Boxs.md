I believe we agreed on three different "colliders". 
* Character box - Deteremines locatoin of character. This box does not need to be large.
* Take Damage box - Determines a spot that can take damage from enemy attacks. This will likely be the largest of the boxes.
* Give Damage box - This is for attacks the character is using. Should probably be the smallest and only active during attacks.

_You can turn objects/children "on and off" via the SetActive() method. So you can use a line like " gameObject.SetActive(false) " to have an object turn itself off_

**NOTE:** These should be **2D** colliders, which is found in physics2D.


