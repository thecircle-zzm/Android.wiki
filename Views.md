# Logical View
Clean architecture:  
![Architecture](https://www.lucidchart.com/publicSegments/view/9de6f2e5-d1de-4d55-9c2f-10ae22060e52/image.png)  
_Note: the architecture has not been fully implemented in the app as of now._  
_Green "pills" indicate what kind of functionality is expected to be in those modules._

# Implementation View
App module | Streaming module
--- | ---
![App](https://i.imgur.com/HLDksIe.png) | ![Streaming](https://i.imgur.com/kxao3TB.png)

# Physical View
![Physical](https://www.lucidchart.com/publicSegments/view/4b2bd405-3c6e-4fc6-90e5-44e4e33ba652/image.png)

# Process View
The bottlenecks for this application are:
- The protocol - RTMP - over TCP. Using an RTP-based protocol over UDP can reduce response time. This is also supported by the Android system (which means that it is optimised to work fast on Android devices).
- The network (not always): if the bandwith is really low, response time can be slower than usual.
- While using the application for a while, the smartphone can heat up. When an Android phone is too hot, the CPU is being throttled. This causes a slower experience. A solution for this is to use a "gaming smartphone" with cooling by fans.