The **FLH** (_FiveLinux Harbour_) package is contained in two libraries: '_libfive.a_' and '_libfivec.a_'; another one, '_libfivex.a_', is also provided, which is only needed for _xHarbour_, as both _Harbour_ and _xHarbour_ use the same library '_libfivec.a_'. Note that on Linux libraries have the '**.a**' extension.

In addition, **FLH** provides a large set of header files (_extension '.CH'_) that implements all the _xBase_ commands needed to create and manage the different GUI objects.

In the sample directory '_/samples_', the file '_build.sh_' is provided for Harbour and '_buildx.sh_' for _xHarbour_. This file shows the correct way to compile and link applications developed with _Harbour_ and **FLH**. In the code of the above file, note the use of _gcc_ after calling the _Harbour_ compiler, to generate the appropriate OBJ file to be linked with the _gcc_ link function.
