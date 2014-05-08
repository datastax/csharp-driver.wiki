## Visual Studio
You can use Visual Studio 2012 and above to build the solution and run the tests.

## Using MSBuild
You can build the solution with [msbuild](http://msdn.microsoft.com/en-us/library/ms164311.aspx) using the `build/build.proj` file.

Example: `MSBuild.exe build/build.proj /v:m /t:test`

### Build targets

#### compile

Clean previous builds and compiles the solution.

```bash
$ MSBuild.exe build/build.proj /v:m /t:compile
```

#### unit-test

Execute `compile` target and runs the test located in the Cassandra.Tests project. 

```bash
$ MSBuild.exe build/build.proj /v:m /t:unit-test
```

To run the unit test, you will need to have the `NUNIT_PATH` environment variable pointing to the bin folder of the Nunit installation path, for example: C:\Program Files (x86)\NUnit 2.6.3\bin


#### test
#### ci