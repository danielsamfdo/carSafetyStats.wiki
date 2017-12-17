Notebook: Warning System Behaviour 

Given Cautious driver who wants a warning ahead of time, we warn the driver.
(10 * Distance between them)

Exp 1:

Cautious Driver => Timely Warning, ie. D = 50, Time to Crash [1.67,5], Agent maximum reward over time. If Trust = 0, Distance before which it will warn is at max 50

In Class Sampler
```
    def random_sample(self):
        self.trust = np.random.choice([0,1,2],1,[0.33,0.33,0.34])[0]
```
In Fourier.py, in class Fourier, in function normalize

trust = trust/2

In Class Sampler
```
    def random_sample(self):
        self.trust = 0
```
In Fourier.py, in class Fourier, in function normalize

trust = trust


Exp 2:

Moderate Driver => Moderate Warning, ie. D = 30, Time to Crash [1,3], Agent maximum reward over time. If Trust = 1, Distance before which it will warn is at max 30

In Class Sampler
```
    def random_sample(self):
        self.trust = 1
```
In Fourier.py, in class Fourier, in function normalize

trust = trust

Exp 3:

Irritant Driver => Rash Warning, ie. D = 10, Time to Crash [0.33,1], Agent maximum reward over time. If Trust = 2, Distance before which it will warn is at max 10

In Class Sampler
```
    def random_sample(self):
        self.trust = 2
```
In Fourier.py, in class Fourier, in function normalize

trust = trust/2

Exp 4: 

Sample all variants of drivers

In Class Sampler
```
    def random_sample(self):
        self.trust = np.random.choice([0,1,2],1,[0.33,0.33,0.34])[0]
```
In Fourier.py, in class Fourier, in function normalize

trust = trust/2
