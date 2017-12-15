Exp 1:
In Class sampler

```
def random_sample(self):
  self.ped_x = 75
```
In the env carbraker.py, next step function:
```
elif(action == 2 and self.state_tuple.ped_x > 0):
  self.reward = 10
  # self.state_tuple = self.state_tuple._replace(ped_x = -1)
  # self.state_tuple = self.state_tuple._replace(ped_y = -1)

if(self.time == 40):
  self.terminated = True
```
In the env carbrake.py in the reset state,
comment the following
```
assert self.ped_x != 75
```

Inside Fourier.py and normalize:

```
if(pos>125):
  pos = 125
ped_pos = (ped_pos + 1)/76.0
pos = (pos)/(125.0)
vel = (vel)/30
```


Exp 2:

Trials : 10

QL Parameters : eps_cnt=200, order=3, alpha=0.1, gamma=1, epsilon=0.01

SARSA Parameters : eps_cnt=200, order=3, alpha=0.05, gamma=1, epsilon=0.01

Note that if you want order = 3, you set order = 2 in code...

In Class sampler

```
def random_sample(self):
  self.ped_x = 75
```

Inside Fourier.py and normalize:

```
if(pos>125):
  pos = 125
ped_pos = (ped_pos + 1)/76.0
pos = (pos)/(125.0)
vel = (vel)/30
```

Inside Car Braker Env and in next step function:
```
  elif(action == 2 and self.state_tuple.ped_x > 0):
      self.reward = 100
      self.state_tuple = self.state_tuple._replace(ped_x = -1)
      self.state_tuple = self.state_tuple._replace(ped_y = -1)

if(self.time == 200):
      self.terminated = True

```
In the env carbrake.py in the reset state,
comment the following
```
assert self.ped_x != 75
```

In Class sampler

```
def random_sample(self):
  self.ped_x = 75
```

Exp 3:

In Class Sampler,

```
def random_sample(self):
        self.ped_x = np.random.uniform(self.ped_posx_low,self.ped_posx_high,1)[0]
```

In the env carbrake.py in the reset state,
uncomment the following
```
assert self.ped_x != 75
```
