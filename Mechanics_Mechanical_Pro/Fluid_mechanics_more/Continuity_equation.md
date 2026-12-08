---
layout: base
---

# Continuity equation 

* $A_iV_i = A_fV_f$

$$\frac{A_i}{A_f} = \frac{V_f}{V_i}$$

$$a = \frac{\partial v}{\partial t}+V\cdot\Delta V$$

* $a_x = u\frac{\partial u}{\partial x}\simeq\frac12(V_i+V_f)\frac{(V_i-V_f)}l$

<div style="text-align: center;">
<img src="AISelect_20261208_113454_SamsungNotes.jpg" alt="image" width="600">
</div>


## Temperature conduction

$$\frac{dT}{dt} = \frac{\partial T}{\partial t}+V\Delta T$$

$$=\frac{\partial T}{\partial t}+\frac{\partial T}{\partial x}\frac{\partial x}{\partial t}+\frac{\partial T}{\partial y}\frac{\partial y}{\partial t}+\frac{\partial T}{\partial z}\frac{\partial z}{\partial t}$$

$$=\frac{\partial T}{\partial t}+u\frac{\partial T}{\partial x}+v\frac{\partial T}{\partial y}+w\frac{\partial T}{\partial z}$$

## Flow rate
$$Q = \int VdA$$

## Bernoulli's principle

* $P+\rho+\frac12\rho v^2 = \text{constant}$

$$\frac{\partial P}{\partial s}+\rho g\sin\theta+2\cdot\frac12\rho v\frac{\partial v}{\partial s} = 0$$

* if $\theta = 0$ then $x = s$

$$\frac{\partial P}{\partial s} = -\rho v\frac{\partial v}{\partial x}$$

$$\int_{P_i}^PdP = -\rho\int v\frac{\partial v}{\partial x}dx$$

$$\rho gh = \frac12\rho v^2$$

$$\sqrt{2gh} = v$$

## Extended Bernoulli Equation
* $Q = AV = \frac{\pi D^2}{4}V$

$$H = \frac{v^2}{2g}+h_L$$

### Darcy weisbach
* $h_f = f\frac LD\frac{v^2}{2g}$

$$h_L = (f\frac LD+\sum k)\frac{v^2}{2g}$$

* $v = \sqrt{\frac{2gH}{1+f\frac LD+\sum k}}$

## siphon

<div style="text-align: center;">
<img src="AISelect_20261208_120322_SamsungNotes.jpg" alt="image" width="250">
</div>


$$P_A = P_E = 0$$

$$\rho gh+0 = \rho gh_4+\frac12\rho v_E^2$$

$$g(h-h_3) = \frac12v_E^2$$

$$v_E = \sqrt{2g(h-h_3)}$$

$$v_E = v_CA = v_DA$$

$$v_E = v_C = v_D$$

$$P_C+\frac12\rho v_C^2 = P_B$$

$$P_C = \rho gh-\frac12\rho2g(h-h_3)$$

$$P_c = \rho g(h-(h-h_3))$$

$$P_c = \rho gh_3$$

$$P_D = P_C-\rho g(h+h2) = \rho g(h_3-h-h_2)$$

