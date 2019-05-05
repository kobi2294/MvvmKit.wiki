# The IoC Package

## Overview
This package contains classes that help use Unity as your IoC container and dependency injection mechanism. 

## IResolver
The `IResolver` interface is meant to be used as an abstraction over an IoC container. Specifically providing API to resolve an item of type `T`.

* Use the `Resolve<T>` method to resolve an instance of type `T`
* Use the `Resolve(Type t)` method for a reflection based non generic resolution.

## UnityResolver
The `UnityResolver` class provides an implementation of `IResolver` that is based on `UnityContainer`. The constructor takes a container as parameter and delegates the resolution requests to it.