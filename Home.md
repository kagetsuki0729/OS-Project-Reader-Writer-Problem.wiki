Welcome to the OS-Project-Reader-Writer-Problem wiki!

***

# Design Flow
## Status of Reader/Writer threads
1. generate in _waitingList_ and wait for _start_
2. is started and wait for _notify_ or lock release
3. get lock and start working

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
Use _condition_  - _condR condW_ to protect critical section
**<br>Reader:**
<br>If there is a writer in status3 then wait 
<br>If there is no reader in status3 then notify writer
**<br>Writer:**
<br>If there is a writer or reader in status3 then wait
<br>If the _priority_ is _Reader_ or the _priority_ is _Writer_ but no writer is waiting, then notify reader