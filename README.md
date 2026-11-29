# Reno X

Reno X is a four-wheel rover designed to develop and test steer-by-wire, electromechanical braking, independent electric propulsion, and adjustable air suspension. Each corner has its own actuators and controller. This layout allows steering angle, brake application, drive torque, and ride height to be commanded separately at each wheel.

## Mechanical design

**Suspension and wheel assembly.** Upper and lower wishbones locate the steering knuckle at each corner. The wheel bolts to a custom hub, and an air shock provides springing and damping. Each shock has its own air circuit for ride-height adjustment.

**Steer-by-wire.** A brushed DC gearmotor acts on each steering arm, with a dedicated position sensor providing steering feedback. The left and right wheels can therefore follow different angle commands on the same axle. Small offsets between those commands allow electronic toe adjustment. At the vehicle level, the same hardware supports counter-phase steering for tighter turns and crab steering with all four wheels pointed in the same direction.

**Electromechanical braking and propulsion.** Each corner pairs a brushless propulsion motor with a separate brushed DC gearmotor that applies and releases the wheel brake. A dedicated sensor tracks brake actuator position, while a wheel-speed sensor measures the resulting wheel motion. Independent brake actuation and drive torque give the controls system two distinct ways to manage slip at a single wheel.

## Electrical architecture

Four Central Drive and Control Units (CDCUs) share a CAN bus, with one CDCU assigned to each wheel. The wiring harness carries power from a central battery to each CDCU on a separate branch. CAN provides the communication path between corners for coordinated steering, braking, and propulsion.

Each CDCU drives the steering, brake, and propulsion motors at its corner and reads the local steering position, brake actuator position, and wheel speed. It also operates a dedicated 12 V air pump and two normally closed solenoid valves. To raise a corner, the CDCU runs the pump and opens the fill valve. To lower it, the CDCU opens the vent valve. Both valves close to isolate the shock between adjustments.

![CDCU overview](assets/cdcu-overview.png)

## Controls

Anti-lock braking (ABS) and traction control are planned development goals. Both depend on estimating how fast each wheel should be rolling for the vehicle’s motion and steering geometry.

Under braking, ABS will use the estimated slip to reduce brake application at a wheel approaching lockup and reapply the electromechanical brake as the wheel recovers. Under acceleration, traction control will reduce the affected motor’s torque request when its wheel spins faster than expected.

The planned workflow is in MATLAB with models of wheel dynamics. Simulation will be used to evaluate slip estimation and controller timing, particularly whether the brake gearmotor can release and reapply the brake quickly enough for ABS. The controller models will then be used to generate C code for integration into the CDCU firmware.
