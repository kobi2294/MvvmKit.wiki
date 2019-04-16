# The Disposables Package
## Overview 
This package contains classes that help to easily create objects that take advantage of the `IDisposable` pattern, and the `using` keyword. Use the static class `Disposables` and it's methods, to create various objects that implement the `IDisposable` interface, and perform all different types of logic when they are disposed.

### Interfaces
| Name | Descrption |
| ---- | ---------- |
| `IDisposableWithData` | Adds a `Data` property that the disposable carries with it |
| `IDisposableWithData<T>` | The generic version of the previos |

### Classes
| Name | Description |
| ---- | ----------- |
| `BaseDisposable` | Base class for disposables, the provides validation, state, and lifecycle hook |
| `BaseDisposableWithData<T>` | Inherits from `BaseDisposable` and adds a `Data` property |
| `Disposables` | Static class with shortcut methods, that create various types of disposables |

## Details
### BaseDisposable
#### Highlights
* Has `IsDisposed` property to check if the object was already disposed
* Has `Validate()` method, that should throws an exception if the object was already disposed
* Has an oberridable `OnDisposed` method that is called when it is disposed.

#### Example
```C#
    public class OneTimeCalc: BaseDisposable
    {
        int _a;
        int _b;

        public OneTimeCalc(int a, int b)
        {
            _a = a;
            _b = b;
        }

        public int Calculate()
        {
            Validate();
            Dispose();
            return _a + _b;
        }

        protected override void OnDisposed()
        {
            base.OnDisposed();
            Console.WriteLine("Disposing Calculator");
        }
    }
```

### BaseDisposableWithData<T>
#### Highlights
* Has a `Data` Property of type `T` that holds a value
* Implements `IDisposableWithData` and `IDisposableWithData<T>`
* Has a constructor that accepts the data
#### Example
```C#
    public class OneTimeCalc : BaseDisposableWithData<(int a, int b)>
    {
        public OneTimeCalc(int a, int b)
            :base((a, b)) {}

        public int Calculate()
        {
            Validate();
            Dispose();
            return Data.a + Data.b;
        }

        protected override void OnDisposed()
        {
            base.OnDisposed();
            Console.WriteLine("Disposing Calculator");
        }
    }

```

