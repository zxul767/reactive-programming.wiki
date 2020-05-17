# `debounce 101`
### Reminder Phrase
_Wait until the dust settles_

This phrase will typically make more sense after you've understood [`debounce 201`](https://github.com/zxul767/reactive-programming/wiki/Debounce-201)

### Informal Definition
`debounce` squashes clusters of events into a single event.

![debounce illustration](https://i2.wp.com/css-tricks.com/wp-content/uploads/2016/04/debounce-leading.png)

### Applications
+ _Search auto-complete_, where you want to wait for a sufficiently long pause between user keystrokes (i.e., _events_) before you trigger a search to a backend system. This can significantly improve performance and responsiveness for the user.

+ _Scrolling-triggered processing_, where sometimes a user can scroll very quickly through a list and you want to "wait until the dust settles" before triggering some processing (e.g., rendering the resulting viewport.)

### Further Reading
For a more in-depth understanding of `debounce`, continue to [`debounce 201`](https://github.com/zxul767/reactive-programming/wiki/Debounce-201)