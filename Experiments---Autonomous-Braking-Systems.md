Exp 2:

Trials : 10

QL Parameters : eps_cnt=200, order=3, alpha=0.1, gamma=1, epsilon=0.01

SARSA Parameters : eps_cnt=200, order=3, alpha=0.05, gamma=1, epsilon=0.01

Note that if you want order = 3, you set order = 2 in code...


Inside Fourier.py and normalize:

```
if(pos>125):
  pos = 125
ped_pos = (ped_pos + 1)/76.0
pos = (pos)/(125.0)
vel = (vel)/70
```

Inside Car Breaker Env and in next step function:
```
  elif(action == 2 and self.state_tuple.ped_x > 0):
      self.reward = 100
      # self.state_tuple = self.state_tuple._replace(ped_x = -1)
      # self.state_tuple = self.state_tuple._replace(ped_y = -1)
```


Get Graph, Get one video - eps 1, eps 200
Put it in a folder.