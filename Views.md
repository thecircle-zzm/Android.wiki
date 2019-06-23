# Logical View
Clean architecture:  
![Architecture](https://www.lucidchart.com/publicSegments/view/9de6f2e5-d1de-4d55-9c2f-10ae22060e52/image.png)  
**Notes:**
* _The architecture has not been fully implemented in the app as of now._
* _Green "pills" indicate what kind of functionality is expected to be in those modules._
* _Each module has a package for unit tests_
* _Dependency Injection will take place in either the app module or in a surrounding layer._

# Implementation View
App module | Streaming module
--- | ---
![App](https://i.imgur.com/HLDksIe.png) | ![Streaming](https://i.imgur.com/kxao3TB.png)

# Physical View
![Physical](https://www.lucidchart.com/publicSegments/view/4b2bd405-3c6e-4fc6-90e5-44e4e33ba652/image.png)  
**Notes:**
* _Arrow direction is only for core data like login info, video packets or chat messages, not for handshakes._

# Process View
The bottlenecks for this application are:
- The protocol - RTMP - over TCP. Using an RTP-based protocol over UDP can reduce response time. This is also supported by the Android system (which means that it is optimised to work fast on Android devices).
- The network (not always): if the bandwith is really low, response time can be slower than usual.
- While using the application for a while, the smartphone can heat up. When an Android phone is too hot, the CPU is being throttled. This causes a slower experience. A solution for this is to use a "gaming smartphone" with cooling by fans.

# View scenario's
![](https://www.lucidchart.com/publicSegments/view/bb58eb78-d49e-4eee-8305-8ab2e664a37b/image.png)
![](https://www.lucidchart.com/publicSegments/view/d1fca0f3-f9e7-4c43-bea2-9746e7f7a615/image.png)