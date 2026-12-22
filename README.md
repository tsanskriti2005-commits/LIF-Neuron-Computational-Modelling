# Computational Modelling of a Leaky Integrate-and-Fire Neuron

## Overview

The Leaky Integrate-and-Fire (LIF) model is a simplified mathematical representation of neuronal membrane dynamics and action potential generation. It describes how a neuron's membrane potential integrates incoming current, leaks towards its resting potential, and generates a spike when a defined voltage threshold is reached.

This project implements the LIF model in Python using numerical simulation to investigate membrane potential dynamics and neuronal firing behaviour under varying input conditions and model parameters.

The analysis covers passive membrane responses, firing-rate characteristics, refractory period effects, noisy stimulation, spike-train patterns, and inter-spike interval (ISI) variability.

**Technologies:** Python, NumPy, Matplotlib, Jupyter Notebook

## Biological Basis of the LIF Neuron Model

Neurons communicate with one another through electrical and chemical signals. Changes in the electrical potential across the neuronal membrane, known as the membrane potential, play a central role in the generation and transmission of neural signals.

The neuronal membrane consists of a lipid bilayer that separates the intracellular and extracellular environments. This bilayer acts as an electrical capacitor, while ion channels present in the membrane provide pathways through which charged ions can move, contributing to the membrane's electrical conductance.

Under resting conditions, the membrane maintains a relatively stable potential difference across it, known as the resting membrane potential. When a neuron receives synaptic inputs or an externally applied current, the movement of ions across the membrane changes the membrane potential.

The membrane behaves like an integrating system: incoming currents contribute to changes in membrane potential over time. However, due to the presence of leak conductances, some of the accumulated charge gradually dissipates. Consequently, the membrane potential does not increase indefinitely under a constant input but approaches a steady-state value.

If the membrane potential reaches a critical threshold, the neuron generates an action potential. In biological neurons, this process involves the activation of voltage-gated ion channels, particularly sodium and potassium channels, resulting in a rapid and transient change in membrane voltage.

Following an action potential, the neuron undergoes a refractory period during which its ability to generate another action potential is temporarily reduced or prevented. The membrane potential subsequently returns towards its resting state.

The Leaky Integrate-and-Fire (LIF) model captures these fundamental principles through a simplified computational representation:

- **Membrane capacitance:** Represents the ability of the neuronal membrane to store electrical charge.
- **Leak resistance:** Represents the dissipation of charge through passive membrane conductances.
- **Integration:** Represents the accumulation of incoming electrical currents and their influence on membrane potential.
- **Threshold:** Represents the critical membrane potential at which a spike is registered.
- **Reset mechanism:** Represents the simplified return of membrane potential following spike generation.
- **Refractory period:** Represents the temporary limitation on subsequent spike generation.

Although the LIF model does not explicitly simulate ion-channel dynamics or reproduce the complete action potential waveform, it provides a computationally efficient framework for studying neuronal membrane dynamics, firing behaviour, and responses to different input currents.

## Mathematical Formulation

The Leaky Integrate-and-Fire (LIF) neuron is represented as a passive RC circuit, in which the neuronal membrane behaves as a capacitor connected in parallel with a leak resistance. The membrane potential, $V_m$, evolves according to:

$$
C_m \frac{dV_m}{dt} = -\frac{V_m-E_L}{R_m}+I(t)
$$

Using the membrane time constant,

$$
\tau_m=R_mC_m
$$

the differential equation can equivalently be expressed as:

$$
\tau_m\frac{dV_m}{dt}=-(V_m-E_L)+R_mI(t)
$$

where:

- $V_m$ represents the membrane potential.
- $E_L$ denotes the resting (leak) potential.
- $R_m$ is the membrane resistance.
- $C_m$ is the membrane capacitance.
- $I(t)$ represents the externally applied input current.
- $\tau_m$ is the membrane time constant, defined as $R_mC_m$.

### Numerical Solution: Forward Euler Method

To simulate membrane dynamics computationally, the differential equation is approximated using the forward Euler method. This numerical integration technique estimates the membrane potential at the next time step using its rate of change at the current time step.

The discretised equation is:

$$
V_{n+1}=V_n+\frac{\Delta t}{\tau_m}
\left[-(V_n-E_L)+R_mI_n\right]
$$

Here, $V_n$ and $V_{n+1}$ denote the membrane potentials at consecutive time steps, $I_n$ represents the input current at the current time step, and $\Delta t$ is the simulation time interval.

Since the forward Euler method approximates continuous membrane dynamics through discrete updates, the numerical solution introduces a degree of approximation. Its accuracy depends on the selected time step, with smaller time steps generally providing a more accurate approximation of the continuous solution.

### Spike Generation and Reset Mechanism

The LIF model incorporates a threshold-based mechanism to represent neuronal action potential generation. When the membrane potential reaches or exceeds the firing threshold, $V_{\mathrm{th}}$, a spike is registered. The membrane potential is then reset to $V_{\mathrm{reset}}$, and a refractory period is imposed, during which further spike generation is temporarily prevented.

This cycle of membrane integration, threshold crossing, spike generation, voltage reset, and refractoriness enables the LIF model to reproduce essential characteristics of neuronal firing while maintaining a computationally simplified representation of membrane dynamics.

## Simulation Methodology

The computational implementation was carried out in successive stages, progressing from passive membrane dynamics to spike-train analysis.

### 1. Passive Membrane Dynamics

The neuronal membrane was initially represented as an RC circuit. Membrane potential responses to applied currents were simulated using the passive membrane equation. The numerical solution obtained through forward Euler integration was compared with the analytical solution, and the effect of time-step selection on numerical accuracy was examined.

### 2. LIF Neuron Implementation

The passive membrane model was extended to incorporate spike generation. A voltage threshold, reset potential, and refractory period were introduced to reproduce the characteristic firing behaviour of the LIF neuron.

### 3. Firing Behaviour and Parameter Sensitivity

The model response was investigated under different input-current amplitudes and neuronal parameter settings. Firing-rate characteristics were examined through an F-I curve, along with the effects of membrane time constant, firing threshold, and refractory period on spike generation.

### 4. Response to Variable Input Currents

Neuronal responses were evaluated using constant, short-pulse, repeated-pulse, ramp, and noisy input currents. The resulting membrane potential trajectories and spike patterns were compared to examine how input characteristics influence firing behaviour.

### 5. Spike-Train Analysis

Spike times and inter-spike intervals (ISIs) were extracted from the simulated responses. ISI distributions, mean intervals, standard deviations, and coefficients of variation were used to assess temporal regularity and variability in neuronal firing.

## Results and Analysis

### 1. Passive Membrane Dynamics

The passive membrane simulations demonstrated the characteristic exponential approach of membrane potential towards its steady-state value under constant input current. Comparison between analytical and numerical solutions showed that the approximation improved with smaller integration time steps.
![Passive membrane response](results/figures/passive_membrane_response.png)

![Analytical and numerical model validation](results/figures/passive_model_validation.png)

![Effect of input current](results/figures/input_current_effect.png)

### 2. Firing-Rate Characteristics

The firing-rate response increased with input current amplitude. The simulated firing rates were:

| Input current (nA) | Firing rate (Hz) |
|---:|---:|
| 0.10 | 0.00 |
| 0.15 | 0.00 |
| 0.20 | 0.00 |
| 0.25 | 55.56 |
| 0.30 | 77.78 |
| 0.35 | 95.56 |
| 0.40 | 112.22 |

The approximate rheobase was 0.20 nA, although no spike was generated at this current within the finite simulation duration.
![Frequency-current relationship](results/figures/FI_curve.png)

### 3. Effects of Membrane Parameters

Increasing the refractory period reduced the firing rate. Similarly, increasing membrane capacitance increased the membrane time constant and reduced the firing rate.

- Refractory period: 0, 2, 5 and 10 ms produced firing rates of 90, 77.78, 62.22 and 47.78 Hz, respectively.
- Membrane capacitance: 0.05, 0.10 and 0.20 nF produced firing rates of 133.33, 77.78 and 41.11 Hz, respectively.
- Increasing the firing threshold from -55 mV to -40 mV reduced the firing rate from 112.22 Hz to 0 Hz.
![Effect of refractory period](results/figures/refractory_period.png)

### 4. Effects of Input Variability

Constant, pulsed, ramp and noisy currents produced distinct firing patterns. Increasing noise amplitude increased the variability of inter-spike intervals, as reflected by the coefficient of variation (CV).

For noise standard deviations of 0.01, 0.05 and 0.10 nA, the corresponding ISI CV values were 0.006, 0.035 and 0.069.
![Constant and noisy input comparison](results/figures/constant_vs_noisy_input.png)

![LIF responses to different noise amplitudes](results/figures/LIF_response_noise_amplitudes.png)

![Noise effect on inter-spike intervals](results/figures/noise_effect_on_isi.png)

![Noise-related ISI variability](results/figures/noise_isi_variability.png)

### 5. Spike-Train Analysis

Constant input produced regularly spaced spikes with an inter-spike interval of approximately 13 ms. Repeated-pulse stimulation produced longer intervals of approximately 49.9 ms, while ramp input generated progressively shorter intervals (20.7, 16.4 and 14.1 ms).

The corresponding ISI coefficients of variation were 0, 0.0028 and 0.1603 for constant, repeated-pulse and ramp inputs, respectively.
![Spike-train comparison](results/figures/spike_train_comparison.png)

![Inter-spike interval comparison](results/figures/isi_comparison.png)

The voltage-response profiles under constant, short-pulse, repeated-pulse and ramp inputs were also compared. These simulations demonstrate how different temporal input patterns influence neuronal membrane dynamics.

![Voltage responses to different input patterns](results/figures/input_pattern_voltage_comparison.png)
## Model Limitations

The LIF model provides a simplified representation of neuronal electrical activity. The following limitations should be considered when interpreting the simulation results:

1. **Simplified action potential dynamics:** Spike generation is represented using a threshold-and-reset mechanism rather than explicit voltage-gated sodium and potassium channel dynamics.

2. **Fixed refractory period:** The refractory period is implemented as a fixed interval and does not distinguish between absolute and relative refractory mechanisms.

3. **Single-neuron representation:** The model does not incorporate synaptic transmission, neuronal connectivity, or network-level interactions.

4. **Simplified input currents:** External stimulation is prescribed mathematically rather than generated through biologically detailed synaptic mechanisms.

5. **Limited stochastic analysis:** Noise responses were examined over selected amplitudes. Multiple independent simulations would be required for a more comprehensive statistical characterisation.

6. **Numerical approximation:** Forward Euler integration introduces discretisation error, and the accuracy of the simulated membrane dynamics depends on the selected time step.

## Reproducibility and Execution

### Requirements

The project was developed and tested using the following environment:

- **Operating System:** Windows 11
- **Python:** 3.14.5
- **NumPy:** 2.5.5
- **Matplotlib:** 3.11.2
- **IPython Kernel:** 7.4.0
- **Development Environment:** Visual Studio Code with Python and Jupyter extensions

### Environment Setup

Clone the repository and navigate to the project directory:

```bash
git clone https://github.com/tsanskriti2005-commits/LIF-Neuron-Computational-Modelling.git
cd LIF-Neuron-Computational-Modelling
```

Create a virtual environment:

```powershell
python -m venv .venv
```

Activate the virtual environment in Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Upgrade pip and install the project dependencies:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Running the Simulations

1. Open the project directory in Visual Studio Code.
2. Open `notebooks/LIF_Neuron_Computational_Modelling.ipynb`.
3. Select the project's `.venv` Python environment as the notebook kernel.
4. Execute the notebook cells sequentially to reproduce the simulations, numerical analysis, and visualisations.

### Output

The notebook generates numerical results and visualisations of neuronal membrane dynamics, firing-rate characteristics, parameter sensitivity, responses to variable input currents, and spike-train behaviour.

The exported figures are stored in the `results/figures/` directory.
