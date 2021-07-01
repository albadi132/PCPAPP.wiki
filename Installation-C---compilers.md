#### install G++ the C++ compiler on Ubuntu 20.04

G++, the GNU C++ Compiler is a compiler in Linux which was developed to compile C++ programs. The file extensions that can be compiled with G++ are .c and .cpp. The aim of this tutorial is to install G++ the C++ compiler on Ubuntu 20.04 LTS Focal Fossa Linux. This will be achieved by installing the build-essential package.

for installing we are recommended installation of the entire development package `build-essential`

1. Install C++ compiler by installation of the development package `build-essential`:

`sudo apt install build-essential`

2. Check C compiler version:

`g++ --version`

3. Create a basic C++ code source. For example let's create hello PCP C++ program. Save the following code as hello.cpp text file:
```
#include <iostream>
using namespace std;

int main() 
{
    cout << "Hello, PCP!";
    return 0;
}
```

Save the above code within hello.cpp file, compile and execute it:

```
$ g++ -o hello hello.cc 
$ ./hello 
Hello, PCP!
```
