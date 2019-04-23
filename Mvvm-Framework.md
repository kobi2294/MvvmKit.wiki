# The Mvvm Framework
The Mvvm package is actually several packages, but it's also a **framework**. It has several base classes that you should use when implementing specific entities of the Mvvm pattern.

* **M for Model** - The most important class here is [[ServiceBase]] which is the base class you should use when implementing any service.
* **VM for View Model** - The most important classes here are [[Bindable]] for "small" view models and [[ComponentBase]] for  view models of components. What is the difference between "small" view models and "component" view models? Read the [[Mvvm Acording to Kobi]] Article for detailed description of our flavour of Mvvm
* **V for Views** - there is no special base class here, and we simply use `UserControl` but we do have several utility classes
* Container - The container holds all 3 parts of MVVM and glues them together. It provides cross layer features such as Dependency Injection, Routing and Navigation, Bootstrapping, and some more.
