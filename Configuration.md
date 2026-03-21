# Configuration

Amberity needs to be configured via a YAML file that provides:

- the list of container to build
- the path to the Amber source code
- a directory where to save the container images
- a directory where to work (e.g., build and test Amber)
- different options concerning the use of MPI, GPU, OpenMP, etc.

An example of a configuration file can be found in the installation directory: `config.yml-example`
