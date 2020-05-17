# `debounce 101`

### Informal Definition
`debounce` squashes clusters of events into a single event.

![debounce illustration](https://i2.wp.com/css-tricks.com/wp-content/uploads/2016/04/debounce-leading.png)
### Applications
+ _Search auto-complete_, where you want to wait for a sufficiently long pause between user keystrokes (i.e., _events_) before you trigger a search to a backend system. This can significantly improve performance and responsiveness for the user.

### Further Reading
For a more in-depth understanding of `debounce`, continue to [`debounce 201`]()