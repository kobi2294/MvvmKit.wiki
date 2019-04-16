# The Weak Delegates package
## Overview
This package contains classes that can be used as replacement for various delegate types such as `Action`, `Func`, events, and multicast delegates. The difference between them and the **"normal"** delegates, is that they hold a weak reference to their target, so that they do not force that target to stay in memory, and allow it to be garbase collected.
## Example

### Interfaces
| Name | Description |
| ---- | ----------- |
| `IWeakActionWithParam1` | Any weak action that has a single parameter |
| `IWeakActionWithParam2` | Any weak action that has 2 parameters |
| `IWeakFunc` | Any weak function |
| `IWeakFunc<TRes>` | The generic variant of `IWeakFunc`, with specific return type |

### Classes
| Name | Description |
| ---- | ----------- |
| `WeakDelegate` | Abstract class that allows to combine a `MethodInfo` and a targer. To check if the target is alive and to execute it. |
| `WeakAction` | Weak version of `Action` |
| `WeakAction<T>` | `WeakAction` with a single parameter |
| `WeakAction<T1, T2>` | `WeakAction` with two parameters |
| `WeakFunc<TRes>` | Weak version of `Func<TRes>` |
| `WeakFunc<T, TRes>` | `WeakFunc` that accepts a single parameter |
| `WeakEvent` | Weak replacement to an event. You can add several listeners - each one is a `WeakAction<object>` |
| `WeakEvent<T>` | Same as `WeakEvent` but with a specific type of event parameter, so listerens are `WeakAction<object, T>` |

### Shortcuts
The `Weaks` static class provides a set of extension methods, all called `ToWeak` which create a Weak delegate wrapper for a specific delegate. For each delegate you need to provide an owner object, that controls the lifespan of the weak delegate in case it is a closure class (which otherwise will be garbase collected instantly).

| From | To | 
| ---- | -- |
| `Action` | `WeakAction` |
| `Action<T>` | `WeakAction<T>` |
| `Action<T1, T2>` | `WeakAction<T1, T2>` |
| `Func<TRes>` | `WeakFunc<TRes>` |
| `Func<T, TRes>` | `WeakFunc<T, TRes>` |

