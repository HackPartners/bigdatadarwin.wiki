There are two form of IDs in Drawin, namely the `uid` and the `rid`. We need to tell the difference between them to be able to make good use of the data, including relevant statistics.

After digging a bit on the topic (docs and queries on our databases) we can draw the following conclusions:

`rid` is the service ID for a specific date.

`uid` is the service ID across all days.

Meaning that, there can be more services (Schedule items) with the same `uid` and different `rid`. `uid` can be used to track the same service across all days, where `rid` uniquely identifies a service on a specific date.

To uniquely identify a service it is probably the safest to use both `rid` and `uid`.