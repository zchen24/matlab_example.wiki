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