# Setup

## Server

### Signal Handler
1. Declare the **sigaction **structure
   1. _The sturcture **sigaction** is used to describe an action to be taken. Defined in the <signal.h> header._ 
   1. _**sa_flags** specifies a set of flags which modify the behavior of the signal._    
   1. The **SA_SIGINFO** flag is specified in `sig.sa_flags = SA_SIGINFO;`.  
   1. **Signal handler** - _Function which is called by the target environment when the corresponding signal occurs._ 
The siginfo_t data type is a structure with a variety of fields. The one we will be calling inside the signal handler is the **si_pid**: _Sending process ID (Client process ID)._ 


### Display PID
1. Create a **pid_t** variable to store the process ID number;  
   1. **PID** - _Process ID_  
   1. **pid_t data type** - _Signed integer type which is capable of representing a process ID._   
1. Get the server PID;
   1. **getpid()** - _Returns the process ID of the current process._
1. Print the PID so that it can be used when running client: ./client [PID] [string]

> int main(void) {   
> > struct sigaction sig;    
> > pid_t pid;      
> >     
> > sig.sa_flags = SA_SIGINFO;   
> > sig.sa_sigaction = signal_handler;    
> > sigaction(SIGUSR1, &sig, NULL);    
> > sigaction(SIGUSR1, &sig, NULL);
> >   
> > pid = getpid();   
> > printf("PID: %d\n", pid);  
> >     
> > while (1)   
> > > pause(); }     

## Client
4. Execute client: `./client [pid] ["message"]`
4. EXIT_FAILURE if arguments are not 3 or if the ID argument is not all numeric 
4. Create signal receptors to receive the confirmation signals from the server (bonus)
4. Convert the PID from argv[1](string) to integer

> int main(int argc, char *argv[]) {   
> > int pid;   
> >       
> > if (argc != 3 || !ft_str_isallnum(argv[1])) {   
> > > exit(EXIT_FAILURE); }   
   
> signal(SIGUSR1, handler);   
> signal(SIGUSR2, handler);   
>    
> pid = ft_atoi(argv[1]);   
> send_message(argv[2], pid); }    

# Message

## ASCII to binary conversion

7. Iterate through the message one character at a time and each character is necessary to send 8 bits (1's and 0's). 
   In my case, SIGUS1R was defined to send 1's and SIGUSR2 was defined to send 0's.

> Letter: 'a'  
> ASCII: 097  
> Binary: 0110 0001  

> Hex: 0x80  
> Decimal: 128  
> Binary: 1000 0000  operation OR

code: `message[i] & (bit >> 0x80)`

### Binary Right Shift Operator: 
The left operands value is moved right by the number of bits specified by the right operand

0110 0001 >> bit(0) = 1000 0000;           
0110 0001 >> bit(1) = 0100 0000;             
0110 0001 >> bit(2) = 0010 0000;   
0110 0001 >> bit(3) = 0001 0000;              
...

### Binary AND Operator:
Binary AND Operator copies a bit to the result if it exists in both operands

**0**1100001   **&**   **1**0000000   =   send signal   **0**;  
0**1**100001   **&**   0**1**000000   =   send signal   **1**;  
01**1**00001   **&**   00**1**00000   =   send signal   **1**;  
011**0**0001   **&**   000**1**0000   =   send signal   **0**;  
...

8. Use kill() to send the corresponding signal to the to the server by using its process ID.
9. Use usleep() to suspend execution for microseconds intervals so that signals are not lost.
10. When message[i] has no character in it the program is stopped

## Binary to ASCII conversion
11. The variables used in signal_handler() need to be "static" so that they will preserve
their value when the new bit (signal) arrives.
The values are reset after we have completes 8 bits that we will the print.
12. Use bitwise operators ^ and | 
12.1	Letter: 'a' = ASCII: 097 = Binary: 0110 0001
12.2	Hex: 0x80 = Decimal: 128 = Binary: 1111 1111
12.3	Using | (OR) to SIGUSR1 and ^ (exclusive OR) for SIGUSR2
12.4	we can convert the bits into characters again (including Unicode characters);

# Server -> Client confirmation. (Bonus)
13 When client receives a SIGUSR1 signal sends "message sent"
13.1	The "flag" in signal_handler blocks other signal
confirmations after the first;
Since the server send a confirmation signal every time
it receives a signal...

# Create message
14 When 8 bits have been received if 'c' is a character it is added to the "message" string
14.1	We allocate memory for a two characters string: 
the one received and the null character
14.2	If we already have characters allocated we need to copy that string and give it 
two more characters for 'c' and 'null'
15 When 'c' is not a character and 8 bits have been received the message string is printed;
16 When client receives a SIGUSR2 signal send "Message received"
16.1	The "message received" confirmation (SIGUSR2 sent by the
server)is sent after the message is print by the server;

# support Unicode characters! (Bonus)
The program as it is supports Unicode characters since it prints the end message instead of groups of eight characters.

### RESOURCES:
* github.com/mlanca-c/Minitalk
* bing.tistory.com/5
* gnu.org/software/libc/manual/html_node/Signal-Handling.html

others:
stack_overflow: "Get PID of the signal sender in C [closed]"
tutorialspoint.com/cprogramming/c_bitwise_operators.htm
wikipedia.org/wiki/C_signal_handling
***


* The pid_t data type is a signed integer type which is capable of representing a process ID.
* Function: pid_t getpid (void); The getpid function returns the process ID of the current process.

!       https://ftp.gnu.org/old-gnu/Manuals/glibc-2.2.3/html_node/libc_554.html

* kill - send a signal to a process or a group of processes
* Function: int kill(pid_t pid, int sig);
* The only signals we can send are SIGUSR1 or SIGUSR2
* SIGUSR1 and SIGUSR2 signals are sent to a process to indicate user-defined conditions.
* printf() is not signal safe; Don't use it inside a signal handler.
* We keep the signal_handler() variables as static since we need to update them and keep track of its values everytime we recieve a new signal
* Changed from signal() to sigaction() to be able to easely get the client PID
->	The siginfo_t contains a variety of data including "si_pid": Process ID of sending process;
	that we can use to send signals to the client to confirm reception (Bonus)

