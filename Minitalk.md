

## Summary:  
The purpose of this project is to code a small data exchange program using UNIX signals.  
  This project is part of the [42 school Lisbon](https://www.42lisboa.com/) curriculum.  



## Project:  
### Mandatory

* Creation of a communication program in the form of a client and server.  
* The server must be launched first, and after being launched it must display its PID.  
* The client will take as parameters:  
  * The server PID.  
  * The string that should be sent.   
* The client must communicate the string passed as a parameter to the server.    
Once the string has been received, the server must display it.  
* Communication between programs should only be done using UNIX signals.  
* The server must be able to display the string pretty quickly. (hint:  1 second for 100 characters is COLOSSAL)   
* The server should be able to receive strings from several clients in a row, without needing to be restarted.  
* Only the two signals SIGUSR1 and SIGUSR2 can be used   



### Bonus

* The server confirms every signal received by sending a signal to the client.
* Support Unicode characters!



## Required knowledge

### Functions:

* **write** _— write to a file descriptor_
* **printf** _— format and print data_
* **signal** _— overview of signals_
* **sigemptyset** _— initialize and empty a signal set_
* **sigaddset** _— add a signal to a signal set_
* **sigaction** _— examine and change a signal action_
* **kill** _— send signal to a process_
* **getpid** _— get the process ID_
* **malloc** _— a memory allocator_
* **free** _— free allocated memory_
* **pause** _— suspend the thread until a signal is received_
* **sleep** _— sleep for a specified number of seconds_
* **usleep** _— suspend execution for microsecond intervals_
* **exit** _— cause normal process termination_

