# OUTPUT

## 1. Heating Tendency - K/s (Kelvin per second)

How fast each air layer is warming up or cooling down. "Tendency" in physics just means rate of change over time ($\frac{dT}{dt}$). For example, when water vapor condenses into a cloud, it releases heat and warms that layer (+); when clouds radiate heat out to space, that layer cools (-). The climate simulator multiplies this rate by its time step (e.g., 1,200 seconds = 20 mins) to get the new temperature.

## 2. Moistening Tendency - kg/kg/s (kg of water vapor per kg of air, per second)

How fast each air layer is gaining or losing water vapor. When moisture condenses into cloud droplets and falls out as rain, water vapor is removed from the air (-); when falling rain evaporates mid-air, humidity increases (+).

## 3. Net Surface Shortwave Flux (NETSW) - W/m^2 (Watts per square meter)

Net solar energy absorbed by the ground. Incoming sunlight minus what the surface reflects back up. Thick clouds block sunlight, dropping this number; clear skies make it high.

## 4. Downward Surface Longwave Flux (FLWDS) - W/m^2 (Watts per square meter)

Infrared heat radiated downward from the atmosphere/clouds to the ground. This is the greenhouse/blanket effect—cloudy, humid nights trap heat and radiate more longwave warmth back down to Earth's surface.

## 5. Snow Rate (PRECSC) - m/s (meters of rain per second)

How fast snow is hitting the ground from convective/subgrid cloud processes (measured as the depth of melted water accumulating per second).

## 6. Rain Rate (PRECC) - m/s (meters of rain per second)

How fast rain is hitting the ground from convective storms and clouds inside that column. (This is notoriously the hardest variable for ML models to predict accurately because rain is spiky—zero most of the time, then suddenly huge during a storm.)

## 7. Visible Direct Solar Flux (SOLS) - $\text{W/m}^2$ (Watts per square meter)

Direct, un-scattered visible sunlight reaching the ground straight from the sun (the kind that casts sharp shadows on a clear day).

## 8. Near-IR Direct Solar Flux (SOLL) - $\text{W/m}^2$ (Watts per square meter)

Direct near-infrared (heat-carrying) sunlight reaching the ground straight from the sun without scattering off clouds.

## 9. Visible Diffused Solar Flux (SOLSD) - $\text{W/m}^2$ (Watts per square meter)

Scattered visible sunlight reaching the ground after bouncing off clouds and air molecules (the soft, even daylight you get on an overcast day).

## 10. Near-IR Diffused Solar Flux (SOLLD) - $\text{W/m}^2$ (Watts per square meter)

Scattered near-infrared solar energy reaching the ground after bouncing through clouds and moisture

$\text{W/m}^2$ ($= \text{J/s/m}^2$)
