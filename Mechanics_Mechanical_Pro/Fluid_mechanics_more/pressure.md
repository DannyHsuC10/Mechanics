---
layout: base
---

# Pressure

$$P = \rho gh$$

* Same liquid, same height, same pressure
* Same pressure at the interface of different liquids

## Altitude, temperature and pressure

$$T = T_0-\beta z$$

$$P = P_0(\frac{1-\beta z}{T_0})^{\frac{g}{\beta k}}$$

$$\frac{dP}{dz} = -\rho g\qquad P = \rho R_sT\qquad\rho = \frac{P}{R_sT}$$

$$\frac{dP}{dz} = \frac{-P g}{RT}$$

$$\frac{dP}{P} = \frac{-g}{RT}dz\qquad T(z) = T_0-\beta z$$

$$\frac{dP}{P} = \frac{-g}{R(T_0-\beta z)}dz$$

$$\int_{P_0}^P\frac1P dP = \frac{-g}{R}\int_0^z\frac1{T_0-\beta z}dz$$

$$\int_{P_0}^P\frac{dP}{P} = \ln(\frac{P}{P_0})$$

$$u = T_0-\beta z\qquad du = -\beta dz\qquad dz \frac{-du}{\beta}$$

$$-\frac gR\int\frac{dz}{T_0-\beta z} = \frac{g}{\beta R}\int\frac{du}{u} = \frac{g}{\beta R}\ln(T_0-\beta z)$$

$$\ln(\frac{P}{P_0}) = \frac{g}{\beta P}\ln(\frac{T_0-\beta z}{T_0})$$

$$\frac{P}{P_0} = e^{\frac{g}{\beta R}\ln(1-\frac{\beta z}{T_0})}$$

$$P = P_0(1-\frac{\beta z}{T_0})^{\frac{g}{\beta R}}$$

$$(\frac{P}{P_0})^{\frac{\beta R}{g}} = 1-\frac{\beta z}{T}$$

$$z = \frac{T}{\beta}-\frac{T}{\beta}(\frac{P}{P_0})^{\frac{R\beta}{g}}$$

$$\Delta z = \frac{T}{\beta}((\frac{P_1}{P_0})^{\frac{R\beta}{g}}-(\frac{P_2}{P_0})^{\frac{R\beta}{g}})$$

## Gauge pressure

$$P_{abs} = P_{gage}+P_{atm}$$

## Pascal's law

$$\frac{F_1}{A_1} = \frac{F_2}{A_2}$$

## Water pressure

$$P = \rho gh$$

$$dF = PdA = \rho gydA$$

* Pressure Center $F = PA = \rho gV_{eq} = \rho gh_cA_{eq}$

$$Fy_p = \int ydF = \rho g\int y^2dA$$

$$Fy_P = \rho gI_x$$

* $I_x$ to the water surface

$$y_P = \frac{\rho gI_x}{F} = \frac{\rho gI_x}{\rho  gy_cA} = \frac{I_x}{y_cA}$$

$$I_x = Ay_c^2+I_{xc}$$


$$y_p = y_c+\frac{I_{xc}}{y_cA}$$

$$r = y_p-y_c = \frac{I_{xc}}{y_cA}$$

$$M = F\cdot r = (\rho gy_c\cdot A)(\frac{I_{xc}}{y_c A})$$

$$M = \rho gI_{xc}$$

> If the torque axis is at the center, the torque is independent of the pressure and height.