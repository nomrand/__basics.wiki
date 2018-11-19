## Hinge Joint
Prepare 2 Objects which has RigidBody Component.
Object1 for joint center(pivot), and Object2 for joint client(move after object1).
1. Attatch [Hinge Joint] to Object2
2. Set Ojbect1 to [Connected Body] (joint pivot object) 
3. Adjust the Object1 anchor point(=pivot of joint), and Object2 anchor point(=rotate center of Object2)
4. (Option) Set rotate angle limit. Check On [Use Limit], and set [Limits Min/Max]. 
[[images/unity/hinge_joint.png]]
play as
[[images/unity/hinge_joint.gif]]

