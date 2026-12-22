# Computational Modelling of a Leaky Integrate-and-Fire Neuron

## Overview

The Leaky Integrate-and-Fire (LIF) model is a simplified mathematical representation of neuronal membrane dynamics and action potential generation. It describes how a neuron's membrane potential integrates incoming current, leaks towards its resting potential, and generates a spike when a defined voltage threshold is reached.

This project implements the LIF model in Python using numerical simulation to investigate membrane potential dynamics and neuronal firing behaviour under varying input conditions and model parameters.

The analysis covers passive membrane responses, firing-rate characteristics, refractory period effects, noisy stimulation, spike-train patterns, and inter-spike interval (ISI) variability.

**Technologies:** Python, NumPy, Matplotlib, Jupyter Notebook

## Mathematical Formulation

The LIF neuron is modelled as a passive RC circuit. Its membrane potential is governed by:

\[
C_m\frac{dV_m}{dt} =
-\frac{V_m-E_L}{R_m}+I(t)
\]

Equivalently,

\[
\tau_m\frac{dV_m}{dt}
=-(V_m-E_L)+R_m I(t)
\]

where:

- \(V_m\): membrane potential
- \(E_L\): resting (leak) potential
- \(R_m\): membrane resistance
- \(C_m\): membrane capacitance
- \(I(t)\): externally applied input current
- \(\tau_m=R_mC_m\): membrane time constant

The differential equation is solved numerically using the forward Euler method. This method approximates the continuous change in membrane potential over discrete time steps:

\[
V_{n+1}=V_n+\frac{\Delta t}{\tau_m}
\left[-(V_n-E_L)+R_mI_n\right]
\]

Here, \(\Delta t\) is the simulation time step. The next membrane potential is estimated using the rate of change at the current time point. Therefore, the numerical solution is an approximation, and its accuracy depends on the selected time step.

When the membrane potential reaches the firing threshold \(V_{\mathrm{th}}\), a spike is registered and the membrane potential is reset to \(V_{\mathrm{reset}}\). A refractory period is then applied before voltage integration resumes.

## Simulation Methodology

The computational implementation was carried out in successive stages, progressing from passive membrane dynamics to spike-train analysis.

### 1. Passive Membrane Dynamics

The neuronal membrane was initially represented as an RC circuit. Membrane potential responses to applied currents were simulated using the passive membrane equation. The numerical solution obtained through forward Euler integration was compared with the analytical solution, and the effect of time-step selection on numerical accuracy was examined.

### 2. LIF Neuron Implementation

The passive membrane model was extended to incorporate spike generation. A voltage threshold, reset potential, and refractory period were introduced to reproduce the characteristic firing behaviour of the LIF neuron.

### 3. Firing Behaviour and Parameter Sensitivity

The model response was investigated under different input-current amplitudes and neuronal parameter settings. Firing-rate characteristics were examined through an F–I curve, along with the effects of membrane time constant, firing threshold, and refractory period on spike generation.

### 4. Response to Variable Input Currents

Neuronal responses were evaluated using constant, short-pulse, repeated-pulse, ramp, and noisy input currents. The resulting membrane potential trajectories and spike patterns were compared to examine how input characteristics influence firing behaviour.

### 5. Spike-Train Analysis

Spike times and inter-spike intervals (ISIs) were extracted from the simulated responses. ISI distributions, mean intervals, standard deviations, and coefficients of variation were used to assess temporal regularity and variability in neuronal firing.