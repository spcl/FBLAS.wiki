Each HLS module is implemented in one or multiple versions, currently stored in the `blas/` folder.
Each module receives and produces data using FIFO buffers (Intel channels). The interface (i.e. how data is received/produced, which tiling schema is supported, etc.), is described in the header of the corresponding implementation file.

In the following, we report the main details of the HLS modules interfaces.

## Level-1

### ASUM

`ASUM` takes the sum of the absolute values. 

`Input`: Data is received from the input stream `CHANNEL_VECTOR_X`. Data elements must be streamed with a padding equal to `W`, the vectorization width used in the module. Padding data must be set to zero.

`Output`: the result is streamed in an output channel at the end of the computation in the channel `CHANNEL_OUT`

