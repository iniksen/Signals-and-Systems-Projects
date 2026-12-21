Sampling Theorem Using Python

Overview

This project demonstrates the Sampling Theorem using Python. It investigates the relationship between the sampling frequency and the original signal frequency through three different sampling conditions: Undersampling, Nyquist Sampling, and Oversampling.

The main purpose is to understand how the sampling frequency affects the representation of a continuous-time signal and to examine the Nyquist criterion.

Theoretical Background

The Sampling Theorem states that a continuous-time band-limited signal can be perfectly reconstructed from its samples if the sampling frequency is at least twice the maximum frequency component of the signal.

The Nyquist criterion is expressed as:

[
f_s \geq 2f_{\max}
]

Where:

- (f_s): Sampling frequency
- (f_{\max}): Maximum frequency component of the signal

The sampling period is defined as:

[
T_s = \frac{1}{f_s}
]

Project Parameters

The original signal is a sinusoidal signal defined by:

[
x(t) = A\sin(2\pi ft)
]

The following parameters are used:

Parameter| Value
Signal amplitude (A)| 1
Signal frequency (f)| 5 Hz
Simulation duration| 1 second
Sampling frequencies| 6, 10, 40 Hz

Sampling Conditions

Three different sampling conditions are investigated:

1. Undersampling

Sampling frequency: 6 Hz

Since the sampling frequency is lower than twice the signal frequency, the Nyquist criterion is not satisfied. This condition can lead to aliasing.

2. Nyquist Sampling

Sampling frequency: 10 Hz

The sampling frequency is exactly twice the signal frequency. This represents the theoretical Nyquist rate.

3. Oversampling

Sampling frequency: 40 Hz

The sampling frequency is greater than the Nyquist rate, resulting in more samples per second and a denser representation of the original signal.

Technologies Used

- Python
- NumPy
- Matplotlib

Implementation

The project uses NumPy to generate the original sinusoidal signal and calculate its sampled values at different sampling frequencies.

Matplotlib is used to visualize the original signal and its sampled points through three separate plots.

Results and Discussion

The simulation illustrates the effect of different sampling frequencies on the representation of a sinusoidal signal.

- Undersampling demonstrates the consequences of sampling below the Nyquist rate.
- Nyquist sampling illustrates the theoretical minimum sampling frequency.
- Oversampling provides a denser set of samples and a more detailed representation of the original signal.

Note: At exactly the Nyquist rate, the selected signal phase causes all sampled values in this particular simulation to be zero. This is a special boundary case and does not mean that Nyquist-rate sampling always produces zero-valued samples.

Conclusion

This project provides a practical demonstration of the Sampling Theorem and the importance of selecting an appropriate sampling frequency.

By comparing undersampling, Nyquist sampling, and oversampling, the relationship between sampling frequency and signal representation can be investigated using Python.

How to Run

1. Clone the repository.
2. Install the required libraries.
3. Run the Python script.

Install dependencies:

pip install numpy matplotlib

Run the project:

python sampling_theorem.py

Author

Electrical Engineering – Telecommunications

Python-based Signal Processing Project