
<pre>

*	Timer Interface.
*	Call appropriate timer function.
*	tv_sec : seconds
*	tv_usec : microseconds

struct timeval{
	long tv_sec;
	long tv_usec;
};
</pre>

<pre>
typedef void (*handler_t)(int irq, void *pdata);
</pre>

**hvmm_status_t timer_init(void);**
*	Initialize timer.
*	Write timer name.
*	Not clear what information need.
*	Before call timer_start
*	e.g. 
*	timer_init();


**hvmm_status_t timer_start(void);**

*	Enable timer interrupt.
*	write cntp_tval, cntp_ctl's enable bit 1, cntp_ctl's mask bit 0.	
*
*	Call before occur timer interrupe
*	e.g.
*	timer_start();

**hvmm_status_t timer_stop(void);**

*	Disable timer interrupt.
*	write cntp_ctl's enable bit 0, cntp_ctl's mask bit 1.
*
*	When enter timer interrupt handler. Call this function.
*	e.g.
*	timer_stop();



**hvmm_status_t timer_add_tick_callback(int irq, handler_t handler);**

*	Register callback function. When timer interrupt occur.
*	irq : interrupt number (e.g. pysical timer -> 30)
*	handler : callback function pointer
*
*	e.g.	
*	timer_add_tick_callback(30, &scheduler_next_event); 	

**void timer_get_time(struct timeval* timeval);**

*	Get current time.
*
*	e.g.
*	struct timeval timeval;
*	timer_get_time(&timeval);
