Welcome to the OS-Project-Reader-Writer-Problem wiki!

***

# Design Flow
## SystemControl.py
### getRandomInterval(_lam_)
* return exponential distribution time<br/>
* _lam_: the number of progress start in a time unit
### avoidStarvation(_currentThreadNumber_)
* wait until all starting threads done
* start the threads which is waiting and _id_ is less than _currentThreadNumber_
### Generator
* wait a random time returned from _getRandomInterval(_lam_)_
* generate _Reader_ or _Writer_
### Scheduler
***
