# SystemC Shape-Classification Neuroprocessor

An educational SystemC model of a neuroprocessor that performs forward-pass classification of binary images representing circles, squares, and triangles. The project focuses on simulating the processor architecture and communication between its components rather than implementing a training framework.

## Overview

The executable loads a network description and an input image, distributes the work across a configurable number of processing elements (PEs), runs inference, and reports the classification result together with simulation statistics.

The simulated architecture includes:

- a control unit and an I/O controller;
- an array of processing elements;
- sigmoid activation units;
- shared memory and configuration memory;
- local weight memories associated with processing elements;
- a communication bus and point-to-point links.

The model accounts for communication and memory transactions and reports execution timing, PE load, and memory usage. It is a SystemC simulation model, not a deployable physical accelerator.

## Technology and requirements

- C++17
- CMake 3.16 or newer, or GNU Make
- SystemC development package (headers and library)
- A C++ compiler compatible with the installed SystemC build

Set `SYSTEMC_HOME` to the SystemC installation directory. The CMake configuration searches the environment variable for the include directory and library directories such as `lib-linux64` and `lib`.

## Project layout

```text
.
├── include/    # SystemC modules and interfaces
├── input/      # Example network configuration and input image
├── src/        # Simulation, network loading, memory and PE implementation
├── CMakeLists.txt
└── Makefile
```

## Build with CMake

Set the SystemC installation path, then configure and build:

```bash
export SYSTEMC_HOME=/path/to/systemc
cmake -S . -B build
cmake --build build
```

The executable is `build/neuro_accelerator`.

## Build with Make

```bash
export SYSTEMC_HOME=/path/to/systemc
make
```

The Makefile also provides a convenience target:

```bash
make run
```

It launches the simulator with four processing elements and the default input file. To remove the generated executable and object files, use `make clean`.

## Run

The default input file is `input/shape_classifier.txt`. Run the simulator from the repository root:

```bash
./build/neuro_accelerator --pe 4
```

A different number of processing elements and an explicit input file can be supplied:

```bash
./build/neuro_accelerator --pe 8 input/shape_classifier.txt
```

`--pe` must be followed by a positive integer. The input file is an optional positional argument; if omitted, the default path is used.

## Network and input format

The sample configuration uses a line-oriented text format. Its main fields are:

```text
image_size 7 7
layer_sizes 15 3
output_labels circle square triangle
inputs <49 numeric values>
```

- `image_size` declares the image width and height. Their product must equal the number of input values.
- `layer_sizes` lists the output width of each network layer. In the example, the network has layers of 15 and 3 neurons.
- `output_labels` supplies a label for each output neuron. The number of labels must match the final layer width.
- `inputs` contains the image values as whitespace-separated numbers. The complete input vector is read from this line.

Blank lines and lines beginning with `#` are ignored. The parser rejects unknown configuration keys and inconsistent dimensions.

### Optional weight file

For a configuration named `shape_classifier.txt`, the loader looks for a companion file named `shape_classifier.weights` in the same directory. It accepts entries in the form:

```text
weights_layer_0 <weight values ...>
weights_layer_1 <weight values ...>
```

Each layer entry must contain exactly the number of weights implied by the previous layer width and the current layer width. Layer indices start at zero.

If a valid companion weight file is not found, or its dimensions do not match the network, the program generates deterministic weights and marks them as untrained. Consequently, the default example can demonstrate the architecture and simulation flow, but meaningful classification accuracy requires suitable trained weights.

## Simulation flow

At a high level, the processor loads and validates the network specification, transfers the network data to the simulated memories, coordinates the processing elements, executes the forward pass, and reads the output vector. The activation units apply the sigmoid function. The bus and point-to-point links model communication transactions and their configured delays.

## Notes

- The number of processing elements is a simulator parameter; it does not change the network's layer dimensions.
- The companion weights file is separate from the input configuration file.
- Results and timing values describe this simulation model and should not be treated as measurements of a physical chip.
