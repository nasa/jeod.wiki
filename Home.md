Welcome to the jeod wiki!

JEOD v5.2 Errata and Known Issues

* Observed on Mac: In the `JeodMemoryTypePreDescriptorDerived` copy constructor, `error: no member named 'exportable' in 'JeodMemoryTypePreDescriptorDerived<Type>'; did you mean 'is_exportable'?`. Recommend renaming the variable, as suggested by the error. This will be fixed in an upcoming release. 

JEOD v5.1 Errata and Known Issues

* Observed on RedHat8-based systems but likely affects other systems in less obvious ways: attempts to use Trick's resize array functionality to resize the `MassPointInit * points;` array in `MassBodyInit` class results in memory stomping issues seemingly due to some loss of control of the underlying C-string in the std::string instances. Recommend allocating as many as needed up front one time. Issue created to switch to an STL vector for future release.
