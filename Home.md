RTOS Main Loop 
    
    Loop {
        if (TIME <= PERIODIC_QUEUE.PEEK().TIME_SCHEDULED){
    		JOB = PERIODIC_QUEUE.DEQUEUE()
    		JOB.RUN()
    		
    		if (JOB.PRIORITY == PERIODIC){
    			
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
