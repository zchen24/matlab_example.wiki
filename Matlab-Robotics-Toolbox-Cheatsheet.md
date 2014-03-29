# About 
This wiki is a cheatsheet 

## General 
**Start RVC**
``` matlab
% make sure Matlab RVC Toolbox is on your path
startup_rvc 
```

**Get help**
``` matlab 
help t2r                 % show tr2 function help 
help SerialLink/ikine    % show SerialLink class ikine function help
```

## Kinematic

**Forward kinematics** 
``` matlab 
% Link 

% SerialLink 

```

**Inverse kinematics**
``` matlab 
robot.ikine6s(T)         % closed form IK for 6 DOF robot (intersecting wrist)
robot.ikine(T)           % numerical IK solution
robot.ikine(T, [0 0], [1 1 0 0 0 0])    % numerical IK with mask
                                        % arg[0]: T goal transform 
                                        % arg[1]: q initial guess for joint position
                                        % arg[2]: M mask for C space goals, only 0 will not be considered 
```


