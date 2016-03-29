# Example: Fit an infinite impulse response (IIR) filter in the frequency domain

The aim in this example is to fit an IIR filter model to the frequency response of a second-order dynamic system.

### Importing required modules
At first, we need to import some core packages and functions.
```python
    import numpy as np
    from scipy.signal import freqz
    from matplotlib.pyplot import figure, cla, show
```
The syntax for importing the required *PyDynamic* routines depends on how it is installed. Here we assume that the **PyDynamic** folder is in PYTHONPATH.
```python
    from misc.filterstuff import db
    import identification.fit_filter as fit_filter
    from misc.SecondOrderSystem import FreqResp
``` 

### Simulating the dynamic system
We want to generate the frequency response of a simulated second-order dynamic system. Therefore, we have to define the resonance frequency, static gain and damping as well as the frequencies at which the frequency response ought to be calculated.
```python
    f0 = 36e3           # system resonance frequency in Hz
    S0 = 0.124          # system static gain
    delta = 0.0055      # system damping

    f = np.linspace(0, 80e3, 30)               # frequencies for fitting the system
    Hvals = FreqResp(S0, delta, f0, f)      # frequency response of the 2nd order system
```

### Fitting the IIR filter
Fitting a digital infinite impulse response (IIR) filter requires defining a sampling frequency and a filter order (polynomial order of numerator and denominator), see also [Wikipedia:IIR filter](https://en.wikipedia.org/wiki/Infinite_impulse_response). Care has to be taken regarding the stability of the fitted filter. In **PyDynamic** the method of adding a time delay is used to obtain a stable filter, following [Vuerinckx et al](http://dx.doi.org/10.1109/ICASSP.1996.543917).
```python
    Fs = 500e3          # sampling frequency
    Na = 4; Nb = 4      # IIR filter order (Na - denominator, Nb - numerator)
    b, a, tau = fit_filter.LSIIR(Hvals, Na, Nb, f, Fs)
```

### Plotting the result
The calculated filter coefficients *b*, *a* and the filter delay *tau* (in samples) can be now be applied to calculate the frequency response of the IIR filter on any frequency grid (up to f=Fs/2).
```python
    fplot = np.linspace(0, 80e3, 1000)             # frequency range for the plot
    Hc = FreqResp(S0, delta, f0, fplot)            # frequency response of the 2nd order system
    Hf = freqz(b, a, 2 * np.pi * fplot / Fs)[1]    # frequency response of the fitted IIR filter
    Hf = Hf*np.exp(2j*np.pi*fplot/Fs*tau)          # take into account the filter time delay tau
```
Using matplotlib, the plotting commands are as follows.
```python
    fig1 = figure(1); cla()
    ax1 = fig1.add_subplot(111)
    ax1.plot(fplot, db(Hc), "+",fplot, db(Hf))
    ax1.legend(('System', 'LSIIR fit'))
    ax1.set_xlabel("frequency / Hz",fontsize=18)
    ax1.set_ylabel("freq. response amplitude / a.u.",fontsize=18)

    fig2 = figure(2); cla()
    ax2 = fig2.add_subplot(111)
    ax2.plot(fplot, np.angle(Hc), "+",fplot, np.angle(Hf))
    ax2.legend(('System', 'LSIIR fit'))
    ax2.set_xlabel("frequency / Hz",fontsize=18)
    ax2.set_ylabel("freq. response angle / rad",fontsize=18)
```
![amplitude of frequency response](https://github.com/eichstaedtPTB/PyDynamic/blob/master/examples/identify_IIR%20figure_1.png?raw=true)

![phase angle of frequency response](https://github.com/eichstaedtPTB/PyDynamic/blob/master/examples/identify_IIR%20figure_2.png?raw=true)