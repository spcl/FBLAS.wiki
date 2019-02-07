
HLS Modules are delivered as OpenCL Kernel. Their interface (detailed in the source file) describe how data must be received and  how it is produced.
The programmer can re-use HLS modules into his own HLS program as well as by composing them.
In this case she have to take into account that channel names must matches (as required by Intel SDK).

The subfolder `blas/helpers` cointains differnt examples of interface modules that can be used to inject data to/from Device RAM.