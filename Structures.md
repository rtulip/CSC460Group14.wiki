## Structures

### Priority Queues:
Two different but similar versions of priority queues would be ideal, one for the PERIODIC_QUEUE and one for the EVENT_QUEUE.

The PERIODIC_QUEUE would require the following functions 
 1. Peek(): 
This function would return the Task in the front of the queue without dequeueing the task.
 2. Dequeue(): 
This function would remove and return the Task in the front of the queue.
 3. Enqueue(Task):
As input this function would take a Task structure and add it to the queue based on the time the task has been scheduled for
 4. Requeue(Task): This function would behave similarly to the Enqueue function, only it would adjust the scheduled time by the periiod of the task before 

The EVENT_QUEUE would require the following functions:
 1. Peek(): This would behave the same way as described above
 2. Find(Time Available): This function would take as input the amount of time available for running a non-periodic task. It would return the PID of the task highest in the queue with run time less than or equal to the available time.
 3. Dequeue(PID): Similar to the periodic queue, this function will remove and return a Task from the queue, however this will remove the task with the input PID instead of only removing the first.
 4. Enqueue(Task): This function would behave the same as with the PERIODIC_QUEUE.
 5. IS_EMPTY(): This function would return a boolean representing if the EVENT_QUEUE is empty or not.

### Tasks
To manage all the information about tasks, it makes sense to consolidate everything required into a single struct. 

Task Structure:
   
    struct Task {
        int PID,             // The Process ID
        int PRIORITY,        // The priority of the Task
        int SCHEDULED_TIME,  // The time the task is supposed to run if PRIORITY == (PERIODIC || DELAYED)
        int PERIOD,          // The period of the task if PRIORITY == PERIODIC
        int OFFSET,          // The phase of the task if PRIORITY == PERIODIC
        int RUNTIME,         // The expected run time of the callback function
        void* CALLBACK       // The callback function defining the work to be done
        void* STRUCTURE      // The custom structure used when running the callback.
    }


