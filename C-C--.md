### AFL

For fuzzing your project with afl, you need a configuration file along with some sample inputs. A simple configuration file looks like this:

```yaml
pathToExecutable: path/executable
pathToMakefile: path/
pathToInput: input_file_samples/
lang: c
args: "@@"
```

The system will make your project using the `Makefile` located in `pathToMakefile`. Then it will run the executable `pathToExecutable` by passing the `args` to it. `@@` will be replaced by sample input files located in `pathToInput`. Other optional configuration filed are:

```yaml
cmake: yes # your package is built by cmake
apt: # list of dependecies
- somepackage 
binary: yes # fuzz only using the binary
shouldConfigure: yes # run ./configure before using make
pre_fuzz: ./script # this script will be run before make
```

Here is the example configuration for [WavPack](https://github.com/dbry/WavPack) project:
```yaml
pathToExecutable: cli/wavpack
pathToMakefile: ./
pathToInput: in/
args: -y @@
dictionary: wav.dict
model: wav.xml
shouldConfigure: no
lang: c++
apt:
-  libssl-dev
fuzzer: aflsmart
pre_fuzz: ./autogen.sh
```

### libfuzzer

To configure your C++ project for fuzzing using libfuzzer you need a harness function that calls the function you want to fuzz. Here is the outline of a harness function:

```c
extern "C" int LLVMFuzzerTestOneInput(const uint8_t *Data, size_t Size) {
  MyFunction(Data, Size);
  return 0;
}
```

The fuzzer will call your function repeatedly and with new data in a loop. You should catch and ignore the expected exceptions that are thrown when you call your function with invalid input.

For more information about the fuzzer and how to run the harness you can visit libfuzzer [documentation](https://llvm.org/docs/LibFuzzer.html).

After making sure your harness works as expected you should create a file named `config` in your repository.

```yaml
pathToExecutable: a.out
pathToMakefile: ./
args: ""
lang: c++
fuzzer: libfuzzer
```

The system will run `make` in `pathToMakefile` directory and then run the `pathToExecutable` binary.


