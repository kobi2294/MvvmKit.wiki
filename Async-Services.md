# Async Services
## Overview
The base layer in MVVM is the model. The Model part consists of two types of classes: Data and Logic. Data classes should be pure "POCO" (Plain old CLR objects - a term that basically means that they should have only get-set properties with no logic). Logic classes are called **Services**. A Service is a decoupled unit of logic. It may have a state, and it should protect it so that the state may only be altered by directly invoking it's methods.

## Key Concepts
This is out philosophy when it comes to service development in MVVM:
* Each service should decide on which threads to run its methods. It is the services choice, not the callers. 
* Each service method must return a `Task` object, to allow the caller to synchronize its logic.
* Stateful services should coordinate execution of methods in order to protect their resources. 
* Stateful services should protect their state, Either by exposing immutable data objects, or by exposing only a copy of their state.
* Services should use **Asynchronous events** to make sure subscribers get to decide on which threads the handler method runs.


## Asynchronous Decoupling
Services may run in the background using the thread pool, they may run in the UI thread, they may even run on their own dedicated set of threads. One of the key concepts of **MVVMKit** is the the service should decide on which thread to run it's method. In many implementations of MVVM the services expose methods, and the calling party decides on which thread to run these methods. In fact, TPL and C# promote this idea. But MVVMKit believes that the service itself should be the one to decide the asynchronous context in which the service runs, thus maintaining what we call: **Asynchronous Enncapsulation**. 

> In MVVMKit, each service picks a `TaskScheduler` the the convention is that it runs all it's method using this TaskScheduler.

Note that not all services neccessarily run in the background. The `NavigationService` for example, is a service that must run in the UI. But it may be invoked by a service that runs in the background, which may be invoked by a view model that runs in the UI. 

## 