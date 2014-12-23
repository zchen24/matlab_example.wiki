## Kinematic
**Configure Robot**
``` matlab 
% standard link 
% theta 
% d
% a 
% alpha 
L(1) = Links([0 0 0 0], 'standard'); 
L(2) = Links([0 0 0 0], 'standard'); 

% Serial Link
robot = SerialLink(L, 'name', 'my two link robot');
```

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
Note 
 * Numerical inverse kinematics method see Chap 7.3.2 and Chap 8.4
 * Closed form: Chap 7.3.1 

## Trajectory Generation & Plot
Should include 
- joint space trajectory generation 
- cartesian space trajectory generation 

``` matlab 
jtraj()
```