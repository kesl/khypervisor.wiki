## Timer Module
Implements Timer functionality such as,
- timer channel: periodic callback at a given time interval
- current time: time since boot-up

## Data Types

### timer_channel_t
<pre>
typedef enum{
	timer_sched = 0;
} timer_channel_t;
</pre>
> Represents a channel where 'time interval' and a callback function can be specified.

### struct timeval
<pre>
struct timeval{
	uint64_t tv_sec;
	uint64_t tv_usec;
};
</pre>
> Represents time in seconds and microseconds.

* tv_sec : seconds
* tv_usec : microseconds


### timer_callback_t
<pre>
typedef void(*timer_callback_t)(void);
</pre>

## Example Usage
<pre>

/* Initialize the timer module 
 * This is required only once in the entire system prior to calls to other functions of Timer module.
 */
timer_init(timer_sched);

/* Set interval 10 to timer_sched channel */
timer_set_interval( timer_sched, 10 );

/* Set cb1 callback function to timer_scehd channel. */
/* cb1 call after 10 interval. */
timer_set_callback( timer_sched, &cb1 );

/* Start timer_sched channel. cb1 call after 10 interval. */
timer_start( timer_sched );
...

/* Remove the call back */
timer_remove_callback(timer_sched, &cb1);

...

void cb1(...) {
    /* the call back function body */
}

</pre>

## Functions

### timer_init(channel)
<pre>
hvmm_status_t timer_init(timer_channel_t channel);
</pre>

> Calling this function is required only once in the entire system prior to calls to other functions of Timer module.


### timer_start(channel)
<pre>
hvmm_status_t timer_start(timer_channel_t channel);
</pre>
> Starts the timer channel specified by 'channel'. The callback, if set, will be periodically called until it's unset or the channel stops by 'timer_stop(timer_channel)'

### timer_stop(channel)
<pre>
hvmm_status_t timer_stop(timer_channel_t channel);
</pre>
> Stops the timer channel specified by 'channel'

### timer_set_interval(channel, interval)
<pre>
hvmm_status_t timer_set_interval(timer_channel_t channel, uint32_t interval);
</pre>
> Sets time interval, in (TBD)seconds, for the timer channel. If the channel has been started and a callback function is set, it will be called in the next interval

### timer_get_interval(channel)
<pre>
hvmm_status_t timer_get_interval(timer_channel_t channel);
</pre>
> Returns the time interval for the timer channel if it was set previously. Unknown value is returned otherwise.

### timer_add_callback(channel,  handler)
<pre>
hvmm_status_t timer_add_callback(timer_channel_t channel, timer_callback_t handler);
</pre>
> Adds a callback function for the timer channel.

### timer_remove_callback(channel, handler)
<pre>
hvmm_status_t timer_remove_callback(timer_channel_t channel, timer_callback_t handler);
</pre>
> Removes the callback function from the timer channel's registered callback function list if it previously has been added.
* channel: The timer channel
* handler: callback function pointer

### timer_get_time(timeval)
<pre>
void timer_get_time(struct timeval* timeval);
</pre>
> Returns current time since boot-up

### timer_c2t(system counter)
<pre>
uint64_t timer_c2t(uint64_t count);
</pre>
> Converts from system counter to milliseconds.

### timer_t2c(milliseconds)
<pre>
uint64_t timer_t2c(uint64_t time);
</pre>
> Converts from milliseconds to system counter.