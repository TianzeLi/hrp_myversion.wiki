(**_TODO: Need to provide more details in this page._**)

We have implemented our own go-to-goal controller, partly due to and partly due to some necessary and heavy features in the ROS navigation package MoveIt and partly because I consider this node as a practice for myself.

As navigation is dependent on the correct localization, we haven't tested it in real scenario, however, the path follower works fine in the simalation. 

We have also add relay to limit the angular and transactional speed within proper scopes. 

To run the path-follower, launch via:
```
roslaunch am_driver path_follow
```

An instance in the simulation:
![](https://github.com/TianzeLi/hrp_myversion/blob/devel/doc/media/path_follow_simulation.png)