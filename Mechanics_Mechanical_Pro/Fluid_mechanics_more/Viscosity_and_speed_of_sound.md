---
layout: base
---

# Viscosity and speed of sound

## absolute(dynamic) visosity ($\mu$)

by netonian fluids
$$\tau = \mu\frac{du}{dy}\qquad\mu = T\frac{dy}{du}$$

* $\tau = F/A$ : Shear stress
* $\frac{du}{dy}$ : velocity gradient

unit : $\mu = F/L^2\cdot t^2$

The shear force changes because of the velocity difference; if the velocity is linearly distributed $\frac{du}{dy} = U/h$, then $\tau = \mu\frac Uh$

$$F = \tau A = \mu\frac{UA}{h}$$

## kinematic viscosity ($\nu$)

$$\nu = \frac{\mu}{\rho}$$

* $mu$ : absolute visosity
* $\rho$ : density

acceleration per unit volume

$$\rho\frac{\partial\mu}{\partial t} = \mu\frac{\partial^2 u}{\partial y^2}$$

$$a_x = \frac{\partial u}{\partial t}$$

$$F_x = dm\frac{\partial u}{\partial t} = \rho\cdot dx\cdot dy\cdot dz\cdot\frac{\partial u}{\partial t}$$

$$F_{top} = \tau_{xy}(y+dy)dxdz$$

$$F_{bottem} = -\tau_{xy}(y)dxdz$$

$$F_{net} = (\tau(y+dy)-\tau(y))dxdz$$

$$ma_{net} = \frac{\partial\tau}{\partial y}dxdydz$$

$$\frac{dF}{dy} = \frac{\partial\tau}{\partial y}dxdz$$

$$\rho\frac{\partial u}{\partial t} = \frac{\partial\tau}{\partial y} = \frac{\partial(\mu\frac{\partial u}{\partial y})}{\partial y} = \mu\frac{\partial^2u}{\partial y^2}$$

* Velocity curvature and rate of change of flow velocity

$$\frac{\partial u}{\partial t} = \nu\frac{\partial^2u}{\partial y^2}$$

## Compare

* $\tau = \mu\cdot\frac{du}{dy}$ : How much shear stress change is caused by the velocity gradient?
* $\frac{du}{dt} = \nu\frac{\partial^2u}{\partial y^2}$ : How does velocity curvature manifest itself in changes in flow velocity?

## Reynolds number ($Re$)

> to Comparing inertial effect and viscosity effect

$$Re = \frac{\rho UL}{\mu} =\frac{UL}{\nu}$$

$$\rho(\frac{\partial u}{\partial t}+u\frac{\partial u}{\partial x}+v\frac{\partial u}{\partial y}) =-\frac{\partial P}{\partial x}+\mu\nabla^2x$$

* inertial effect : $\frac{F_{inertial}}{V} = \rho\frac{U^2}{L}$
* viscosity effect : $\frac{F_{viscosity}}{V} = \mu\frac{U}{L^2}$

$$\frac{F_{inertial}}{F_{viscosity}} = (\rho\frac{U^2}{L})/(\mu\frac{U}{L^2}) = \frac{\rho UL}{\mu}$$

* small $Re$ : Suppressing velocity differences (laminar flow)
* big $Re$ : High inertia, Newtonian forces dominate (turbulent flow)

## Compressible flow

$$dP = E_V\frac{d\rho}{\rho}\qquad E_V = dP\frac{\rho}{d\rho}$$

* $c$ : speed fo sound

$$c^2 = (\frac{\partial P}{\partial \rho})$$

$$c = \sqrt{E_V/\rho}$$

$$E_V = \rho C^2$$

$$\sum F = ma$$

$$F = PA-(P+dP)A = -AdP$$

$$m = \rho Adx\qquad a = \frac{\partial u}{\partial t}$$

$$\rho Adx\frac{\partial u}{\partial t} = -P$$

* $\rho\frac{du}{dt} = \frac{dP}{dx}$ : Inertia Dominance
* $\frac{\partial \rho}{\partial t} = \frac{\partial\rho u}{\partial x}$ : Because of the law of conservation of mass, total mass comes from changes in flow rate.

$$P = E_V\frac{\partial \rho}{\rho}\qquad \rho = \rho_0+\rho'$$

$$rho' = E_V\frac{\rho'}{\rho_0}\qquad\rho'<<1$$

$$\frac{\partial\rho'}{\partial t} = E_V\frac{\partial u}{\partial x}$$

$$\frac{\partial^2\rho'}{\partial t^2} = E_V\frac{\partial}{\partial x}(\frac{\partial u}{\partial t})$$

$$\frac{\partial u}{\partial t} = \frac{-1}{\rho_0}\frac{\partial P'}{\partial x}$$

$$\frac{\partial^2P'}{\partial t^2} = \frac{E_V}{\rho_0}(\frac{\partial^2\rho'}{\partial x^2})$$

> Sound wave equation : $\frac{\partial^2P'}{\partial t^2} = \frac{E_V}{\rho_0}(\frac{\partial^2\rho'}{\partial x^2})$

$$\frac{\partial^2P'}{\partial t^2} = c^2(\frac{\partial^2\rho'}{\partial x^2})$$


$$c^2 = E_N/\rho_0\qquad c = \sqrt{E_N/\rho_0}$$

* $P'(x,t) = P_a\cos(kt-\omega t)$

$$\frac{\partial^2P'}{\partial t^2} = -\omega^2\rho'\qquad\frac{\partial^2P'}{\partial x^2} = -k^2\rho'$$

$$-\omega^2\rho' = \frac{E_V}{\rho_0}k^2\rho'$$

$$\frac{\omega^2}{k^2} = \frac{E_V}{\rho_0}\qquad c=\frac{\omega}{k}$$

* $c = \sqrt{E_V/\rho_0}\qquad E_V = c^2\rho$

| inertial ($m$) | viscosity ($b$) |
| :--------: | :--------: |
| $\frac{\partial^2P'}{\partial t^2} = c^2(\frac{\partial^2\rho'}{\partial x^2})$     | $\frac{\partial u}{\partial t} = \nu\frac{\partial^2u}{\partial y^2}$     |
| First order | Second order |
| $c^2E_V/\rho$| $\nu = \mu/\rho$ |
| Restoring force and inertia | Reduce speed difference |

* $c^2 = (\frac{\partial P}{\partial \rho})_s = E_V/\rho$