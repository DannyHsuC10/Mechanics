---
layout: base
---

# Velocity Field

## Still

$$\frac{dP}{dz} = -\rho g$$

## Linear motion

$$\frac{dz}{dy} =\frac{-a_y}{g+a_z}$$

$$\tan\theta = \frac{a_y}{g+a_z}$$

$$\frac{\partial P}{\partial x} = -\rho a_x\qquad\frac{\partial P}{\partial y} = -\rho a_y\qquad\frac{\partial P}{\partial z} = -\rho a_z$$

* $\rho a = -\nabla P$ Gradient is the direction of fluid acceleration.

$$F + \frac{\partial P_{yz}}{\partial x}+\frac{\partial P_{xz}}{\partial y}+\frac{\partial P_{xy}}{\partial z} = 0$$

$$-\frac{dF}{dV} = \frac{\partial P_{yz}}{\partial x}+\frac{\partial P_{xz}}{\partial y}+\frac{\partial P_{xy}}{\partial z}$$

$$0 = -\rho a_ydy-\rho a_zdz$$

$$a_zdz = a_ydy$$

* $\tan\theta = \frac{a_z}{a_y} = \frac{dy}{dz}$

## angular motion

$$-\rho a = \nabla P = \frac{\partial P}{\partial r}e_r+\frac1r\frac{\partial P}{\partial\theta}e_\theta+\frac{\partial P}{\partial z}e_z$$

$$ds = rd\theta$$

$$\frac{dP}{ds} = \frac1r\frac{\partial P}{\partial \theta}$$

$$a_r = r\omega^2\qquad a_\theta = r\alpha\qquad a_z = g$$

$$\frac{\partial P}{\partial r} = \rho(-r\omega^2)\qquad\frac{\partial P}{\partial z} = -\rho g$$

if $\omega$ is a constent $dP = \frac{\partial P}{\partial r}dr+\frac{\partial P}{\partial z}dz$

$$dP = \rho r\omega^2dr+\rho gdz$$

$$0 = \rho r\omega^2dr+\rho gdz$$

$$r\omega^2dr = gdz$$

$$\frac{dz}{dr} = \frac{r\omega^2}{g}$$

$$z(r) = \int\frac{r\omega^2}{g}dr = \frac{r^2\omega^2}{2g}$$

$$P = \frac{\rho r^2\omega^2}{2}$$

## velocity

* $u$ : velocity x
* $v$ : velocity y
* $w$ : velocity z

$$v = \sqrt{u^2+v^2+w^2}$$

stagnation : $v = 0$

Streamlines: Points below the curve are in the same direction as the local velocity. "How do all points move instantaneously?"

$$\frac{u(x)}{v(y)} = \frac{dx}{dy}\qquad\int\frac{dy}{v(y)}= \int\frac{dx}{u(x)}$$

Track: The trajectory of a particle passing through a specified location. "the path a particle takes"

$$\frac{dx}{dt} = f(x)\qquad \int\frac{dx}{f(x)} = \int_{t_i}^{t_f}dt$$

$$\frac{dy}{dt} = g(x)\qquad\int\frac{dy}{g(x)} = \int_{t_i}^{t_f}dt$$

## acceleration field

$$u = f(x,y,z,t)\quad v = f(x,y,z,t)$$

$$a_x = \frac{du}{dt} = \frac{\partial u}{\partial t}+\frac{\partial u}{\partial x}\frac{\partial x}{\partial t}+\frac{\partial u}{\partial y}\frac{\partial y}{\partial t}+\frac{\partial u}{\partial z}\frac{\partial z}{\partial t}$$

$$=\frac{\partial u}{\partial t}+ u\frac{\partial u}{\partial x}+v\frac{\partial u}{\partial y}+w\frac{\partial u}{\partial z}$$


$$a_y = \frac{dv}{dt} = \frac{\partial v}{\partial t}+\frac{\partial v}{\partial x}\frac{\partial x}{\partial t}+\frac{\partial v}{\partial y}\frac{\partial y}{\partial t}+\frac{\partial v}{\partial z}\frac{\partial z}{\partial t}$$

$$=\frac{\partial v}{\partial t}+ u\frac{\partial v}{\partial x}+v\frac{\partial v}{\partial y}+w\frac{\partial v}{\partial z}$$

$$a_z = \frac{dw}{dt} = \frac{\partial w}{\partial t}+\frac{\partial w}{\partial x}\frac{\partial x}{\partial t}+\frac{\partial w}{\partial y}\frac{\partial y}{\partial t}+\frac{\partial w}{\partial z}\frac{\partial z}{\partial t}$$

$$=\frac{\partial w}{\partial t}+ u\frac{\partial w}{\partial x}+v\frac{\partial w}{\partial y}+w\frac{\partial w}{\partial z}$$

| steady flow | unsteady flow |
| :--------: | :--------: |
| $\frac{\partial u}{\partial t} = 0$     | $\frac{\partial u}{\partial t}\not=0$     |

$$a_x = \frac{\partial u}{\partial t}+u\frac{\partial u}{\partial x}$$

if $\frac{\partial u}{\partial t}+u\frac{\partial u}{\partial x} = 0$, then $a_x = 0$

Eulerian form

$$u(x,t) = \frac{\partial x}{\partial t}$$

$$a_x(x,t) = \frac{\partial u}{\partial t}+u\frac{\partial u}{\partial x}$$

Lagrangian form

$$\frac{\partial x}{\partial t} = u(x,t) = f(x)g(t)$$

$$\int\frac{dx}{f(x)} = \int\frac{dt}{g(t)}$$

$$x = X(t)\qquad x = h(t)e^{r(t)}$$

$$v = f(X(t),t)\qquad v = h(t)r'(t)e^{r(t)}$$

$$a = f'(X(t),t)\qquad a= h(t)r'(t)^2e^{r(t)}$$