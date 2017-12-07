Welcome to the OS-Project-Reader-Writer-Problem wiki!

***

# Design Flow
## Status of Reader/Writer threads
* generate in _waitingList_ and wait for _start_
* is started and wait for _notify_ or lock release
* get lock and start working

***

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
* start the thread which has priority or there is no threads start at that time
* if _counter_>=_starveThreshold_ then store _currentThreadNumber_ and do _avoidStarvation_
***
## Book.py
Use _condition_ to protect critical section
