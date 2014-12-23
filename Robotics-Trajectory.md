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
