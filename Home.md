# Project 2 Overview
## Introduction
For CSC 460 at UVic, we need to create a variation on a TTA Scheduler which incorporates interrupts, non-periodic tasks, and task instances. This is an overview of our approach to the problem.

## RTOS Planning & Design
Here is the rough outline of the RTOS we're creating for project 2.

RTOS Main Loop 
    
    Loop {
        if (TIME <= PERIODIC_QUEUE.PEEK().TIME_SCHEDULED) {
            JOB = PERIODIC_QUEUE.DEQUEUE()
            JOB.RUN()

            if (JOB.PRIORITY == PERIODIC) {
    			
                PERIODIC_QUEUE.REQUEUE(JOB)

            }

        } else if (EVENT_QUEUE.EMPTY() == false) {
            AVAILABLE_TIME = PERIODIC_QUEUE.PEEK().TIME_SCHEDULED - TIME - OVERHEAD BUFFER
    	
            PID = EVENT_QUEUE.FIND(AVAILABLE_TIME)
            JOB = EVENT_QUEUE.DEQUEUE(PID)
    	
            JOB.RUN()
    	
        } else {
            //todo
        }
    }


### API:
RTOS API Calls
    
    int addPeriodicTask(void* Callback, void* Structure, int Period, int Offset) { ... } 
    int scheduleOneShotTask(void* Callback, void* Structure, int Priority) { ... }
    int scheduleOneShotDelayedTask(void* Callback, void* Structure, int Delay) { ... }
    boolean killTask(int PID) { ... }

Each of addPeriodicTask, scheduleOneShotTask, and scheduleOneShotDelayed task must return the PID of the new task. The killTask API call must return if the task was removed successfully or not. 

### Glossary:
#### TIME
The current time as monitored by the system

#### PERIODIC_QUEUE
This is a queue responsible for scheduling all periodic & time sensitive tasks. For a project larger than 
this, a priority queue would be ideal, as it would be efficient to enqueue a task into the proper position in the queue based on the wait time.

#### EVENT_QUEUE
This is a queue responsible for scheduling all non-periodic tasks. Scheduling would be based purely on priority, thus this would ideally be another implementation of a priority queue. 
