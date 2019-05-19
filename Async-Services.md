# Async Services
## Overview
The base layer in MVVM is the model. The Model part consists of two types of classes: Data and Logic. Data classes should be pure "POCO" (Plain old CLR objects - a term that basically means that they should have only get-set properties with no logic). Logic classes are called **Services**. A Service is a decoupled unit of logic. It may have a state, and it should protect it so that the state may only be altered by directly invoking it's methods.

## Asynchronous aspects of services
Services may run in the background using the thread pool, they may run in the UI thread, they may even run on their own dedicated set of threads. One of the key concepts of **MVVMKit** is the the service should decide on which thread to run it's method. In many implementations of MVVM the services expose methods, and the calling party decides on which thread to run these methods. In fact, TPL and C# promote this idea. But MVVMKit believes that the service itself should be the one to decide the asynchronous context in which the service runs, thus maintaining what we call: **Asynchronous Enncapsulation**. 

