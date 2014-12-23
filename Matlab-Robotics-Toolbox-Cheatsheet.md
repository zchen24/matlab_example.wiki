**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [About](#about)
	- [General](#general)
	- [Position and orientation](#position-and-orientation)
		- [2D](#2d)
		- [3D Rotation](#3d-rotation)
	- [Trajectory](#trajectory)
		- [Orientation Interpolation](#orientation-interpolation)
	- [Kinematic](#kinematic)
	- [Trajectory Generation & Plot](#trajectory-generation-&-plot)
	- [Dynamics](#dynamics)

# About 
This wiki is a cheatsheet for Matlab RVC Toolbox.

Note:   
RVC = Robotics + Vision + Control   
Book refers to _Robotics, vision and control fundamental algorithms in MATLAB_ by Peter Corke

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

## Position and orientation
### 2D
``` matlab
% SE2 3x3 matrix
% x = 1, y = 2, theta = 30 deg 
T1 = se2(1, 2, 30*pi/180);

% plot SE2, frame name = '1', color = red
trplot2(T1, 'frame', '1', 'color', 'r'); 

p = [0 1]';    % 2x1 vector euclidean form
hp = e2h(p);   % euclidean to homogeneous 3x1 vector
p = h23(hp);   % homogeneous to euclidean
```

### 3D Rotation
**Rotation**
``` matlab
R = eye(3);  % identity 3x3
trplot(R);   % plot rotation

R = rotx(pi/2);  % rotate around x axis pi/2 same for roty, rotz
tranimate(R);    % animate rotation from world to R
```

**Euler**
``` matlab
% R = Rz * Ry * Rz 
R = eul2r(0.1, 0.2, 0.3)   % euler to rotation
tr2eul(R)      % rotation to euler, returns [0.1 0.2 0.3]
```

**Axis angle**
```
R = angvec2r(pi/2, [1 0 0]);   % rotation around x for pi/2 deg 
T = angvec2tr(pi/2, [1 0 0]);  % 4 by 4 homogeneous form
[theta, v] = tr2angvec(R);     % rotation to angle + axis
[theta, v] = tr2angvec(T);     % transform to angle + axis
```

**Quaternion**
``` matlab
```

Reference: 
 - RVC: Chapter 2

## Trajectory

###Smooth 1D
``` matlab
% Quintic interpolation
tpoly(0, 1, 50);                  % 0 to 1 in 50 steps, plot s, sd, sdd 
[s, sd, sdd] = tpoly(0, 1, 50);   % same as above, returns s, sd, sdd
tpoly(0, 1, 50, 0.5, 0);          % specify start & stop velocity

% Linear segment with parabolic blend (LSPB)
s = lspb(0, 1, 50);
```

### Orientation Interpolation 

**Convert to RPY**

```matlab
% construct R0, R1 
R0 = rotz(-1) * roty(-1);
R1 = rotz(1) * roty(1);

% convert to rpy 
rpy0 = tr2rpy(R0); rpy1 = tr2rpy(R1); 

% create traj
rpy = mtraj(@tpoly, rpy0, rpy1, 50);

% animate result
tranimate(rpy2tr(rpy));
```

**Quaternion** 

```matlab
% convert to quat
q0 = Quaternion(R0);
q1 = Quaternion(R1);

% interp (SLERP: Spherical Linear Interpolation)
q = interp(q0, q1, [0:49]/49);   % note r is clipped to [0,1] 

% animate result 
tranimate(q);
```

### Cartesian Motion

**Simple Cartesian Interpcomingolation**   
 ```matlab
% construct T0, T1 
T0 = transl(0.4, 0.2, 0) * trotx(pi);
T1 = transl(-0.4, -0.2, 0.3) * troty(pi/2) * trotz(-pi/2);

% interp 
trinterp(T0, T1, 0.5)  % get mid pose
Ts = trinterp(T0, T1, [0:49]/49);

% animate 
tranimate(Ts);
```

**Plot xyz and rpy for analysis**
```matlab
% translation
p = transl(Ts);  % get xyz 
plot(p);   % plot xyz 

% rpy
rpy = tr2rpy(Ts);   % get rpy part
plot(rpy);   % plot rpy
```

ISSUE: discontinuity in velocity and acceleration

**Smooth Cartesian Interpolation**  
```matlab
% use lspb to get smooth velocity profile
Ts = trinterp(T0, T1, lspb(0, 1, 50));
tranimate(Ts);

% convenience function, does exact same thing
Ts = ctraj(T0, T1, 50);
tranimate(Ts);
```

### SO3/SE3 Velocity (Time Varying Coordinate Frames)

**Angular Velocity**  
Angular velocity ```w = [wx wy wz] ```
  * direction: the rotation axis 
  * magnitude: rate of rotation 

``` matlab
% compute Rotation velocity
Rd(t) = S(w)R(t)    % eq 3.4

% skew
S = skew(w) 

% vec 
w = vex(S)'

% compute w 
% Rdelta = R1 * R0'
Rdelta = rotx(0.001) * roty(0.002) * rotz(0.003) 
w = vex(Rdelta - eye(3,3))'

% Transform 
T0 = transl(1,2,3) * trotx(1) * troty(1) * trotz(1);
T1 = T0 * transl(0.01, 0.02, 0.03) * trotx(0.001) * troty(0.002) * trotz(0.003);

% T delta 
d = tr2delta(T0, T1); 
```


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

## Dynamics 
Dynamics library 

```
# different dynamics terms 
```