# `debounce 101`
### 📗 Informal Definition
> _Wait until the dust settles_

`debounce` squashes clusters of events into single events.

![debounce illustration](https://i2.wp.com/css-tricks.com/wp-content/uploads/2016/04/debounce-leading.png)

### Applications
+ _Search auto-complete_, where you want to wait for a sufficiently long pause between user keystrokes (i.e., _events_) before you trigger a search to a backend system. This can significantly improve performance and responsiveness for the user.

+ _Scroll-triggered processing_, where sometimes a user can scroll very quickly through a list and you want to "wait until the dust settles" before triggering some processing (e.g., rendering the resulting viewport.)

+ _Detecting multi-click events_, where you want to process some event only on double or even triple clicks of the mouse.

### ⚠️ Caveats
The image above depicts the basic idea for `debounce`, but it can be misleading. The filtered event is never really emitted at the same time it was processed because, by its own nature, `debounce` needs to wait for a certain period of time, so the event will instead be emitted sometime after the last event in the cluster.

### 📚 Further Reading
For a more in-depth understanding of `debounce`, continue to [`debounce 201`](https://github.com/zxul767/reactive-programming/wiki/Debounce-201)