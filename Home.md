# Project Wiki

## [Notes](https://github.com/mechmotum/gait-closed-loop-id/wiki/Notes) 

## Tasks

Maybe this is a good way to further develop this:

* Copy a task into an issue, where it can be further developed until completion.
* After completing a task, move it to the "completed" list and link to a new wiki page where the work is documented.  Documentation could be written so it is suitable for copying into a publication.

## Project tasks (completed)

## Project tasks (uncompleted)

* Jason: copy Gait2d code to this repository so it can be freely changed
* Model development: Torque-driven gait model with belt speed input.
  * Implicit dynamics: f(x,xd,u,p,v) = 0.  Jacobians will be generated automatically.
  * Belt speed v goes into the friction force calculation.
  * Write appropriate tests.
* Generate synthetic data
  * Create one average gait cycle from raw marker data, one participant
  * Solve trajectory optimization, tracking marker data and minimizing effort, finding open loop torques u0(t) and trajectory x0(t)
  * Create a feedback controller u(x,t) = u0(t) + K*(x(t)-x0(t)).  K being a simple PD controller will work (we did it in the past).
  * Simulate a long duration walk while applying belt speed perturbations we have recorded in one participant.  Simulation should use the same time discretization we want to use in trajectory optimization, e.g. Backward Euler, solve x(t+h) from f(x(t+h),(x(t+h)-x(t))/h, u(x(t+h),t+h), v(t+h)) = 0.
* Use synthetic data to identify K with the open loop approach (linear least squares fit)
  * This has the potential to keep us occupied too long (see below) so maybe skip it.
  * This should give the exact K when using angles, angular rates, and torques from the simulation.
  * Explore how the estimated K will deteriorate when the simulation is affected by motor noise added to the controller.
  * Explore how the estimated K will deteriorate when the measured angles and torques are affected by measurement noise.
  * Explore how the estimated K will deteriorate when the torque is calculated from simulated motion and ground reaction forces, as we do in real experiments possibly after adding noise and vibration.
* Use synthetic data to identify K with a closed loop approach
  * Write code for doing this with trajectory optimization. Optimization objective is tracking marker trajectories.
  * Test with synthetic data.  This should produce the exact K, because all equations are exactly the same as used when generating the synthetic data.\
  * See if this is robust with respect to noise in the data.
  * See if this is robust with respect to poor initial guess.
  * Test with real data.  Then do all subjects. Done.
* Possible alternative closed loop system identification method: shooting
  * This is an unconstrained optimization and can possibly use a global optimizer such as CMA-ES (like in SCONE) which typically can handle up to 100 parameters.
  * We could even use SCONE as a tool to solve this problem.
  * Same model, same objective. 
  * Initial guess needs to be a controller that can already handle perturbations (such as the controller that generated the synthetic data).
  * Robust with respect to noise in the data?
  * Robust with respect to poor initial guess?



