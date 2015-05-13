### Reclaiming Memory
Once you eliminate common possible causes [(see list below)](#Common-Causes):

1. Evaluate `10 timesRepeat: [ Smalltalk garbageCollect ].`
1. [World menu]>System>[Do image clean up]


### Common Causes

##### Monticello
Try to open monticello and select any repo, right click and clear the package cache.

##### Windows
Close all windows

##### Tiling Window Manager
It is a great tool, but yes it gobbles memory. Every once in a while, disable it, GC [as described above](#Reclaiming-memory), and re-enable.

##### Your code
Do any of your (class/pool variable) singleton instances store data? Add a #clearAll or #reset (mySingletonVar := nil) to the class side -- or whatever fits your app -- and do that before that #garbageCollect block. [In fact, put that in some XXXAdmin class]

##### Miscellaneous
NB: These may take some time to run, especially in a larger image

###### Built-in Report
For a fairly long report on the image and memory hogs, evaluate `SmalltalkImage current reportCPUandRAM`. It writes files in the image folder containing all the information. Takes a while to run.

###### Roll your own
    ((Object allSubclasses collect: [ :aClass |
        aClass -> aClass allInstances size])
        sort: [ :a :b | a value > b value ]) inspect