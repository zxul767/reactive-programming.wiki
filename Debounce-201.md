# `debounce 201`
### Expanded Definition
You can think of `debounce` as a way to compress a stream of events by grouping them into clusters such that the "distance" between consecutive events in each cluster is always less than a given value.

![debounce illustration](https://i2.wp.com/css-tricks.com/wp-content/uploads/2016/04/debounce-leading.png)

A typical call would look like this:

```python
out_stream = debounce(in_stream, min_pause_length='100ms', keep='leading')
```

Which means that `out_stream` will contain only the leading events of clusters of events in `in_stream` that are separated by a pause of 100 milliseconds or more.

### Parameters
That "distance" (named `min_pause_length` in the example code above) is always a parameter to `debounce`, and can alternatively be thought of as the length of the "pause" between two events that will determine whether they go into separate clusters.

The other less common parameter to `debounce` is which element of each cluster do we want to keep in the output stream. Typically, the last element is used, but some implementations give the flexibility to choose between the first and the last. In theory, you could also choose to keep some arbitrary element, but there are not many applications where that could be useful, and the implementation becomes more complex, so the benefit-cost ratio decreases.

### Further Reading
For a more in-depth understanding of `debounce`, continue to [`debounce 301`]()

### Related
[`debounce 101`](https://github.com/zxul767/reactive-programming/wiki/Debounce-201)