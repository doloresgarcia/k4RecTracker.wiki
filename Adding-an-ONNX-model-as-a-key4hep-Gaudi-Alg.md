Some notes on the process:

## Exporting the model:
The model, trained in pytorch, needs to be exported to onnx. Pytorch has a new dynamo graph compilation for model that allows more complex architectures and functions: `torch.onnx.dynamo_export`. This tutorial shows go to get started, plotting the graph with Netron can be very helpful for debugging. https://pytorch.org/tutorials/beginner/onnx/export_simple_model_to_onnx_tutorial.html

### Problems:
* The graph does not export: some functions or classes may not be supported, usually you have to be careful with if statements and libraries that are not native pytorch also cuda kernels. I had problems like this and contacted the onnxscript team. Eg. [Pytorch issue](https://github.com/pytorch/pytorch/issues/124160)
* Graph did not compile: in a reasonable time [Onnxruntime issue ](https://github.com/microsoft/onnxruntime/issues/20354). Some solutions to this problem included reducing the number of constants being included as nodes in the graph and making them arguments of the model that were passed to the layers. E.g. basis matrices that were used to multiply coefficients inside layers. Also, disabling the graph optimization made it compile faster `.SetGraphOptimizationLevel(GraphOptimizationLevel::ORT_DISABLE_ALL);`. I think this is because otherwise it goes through the graph and tries to optimize nodes and loops and such, and with a really big graph this can take forever. 
* Model does not give the same results: when loading the exported model using onnx. This was due to some indexing issues that were introduced by indexing tensors as `[...,[index]]`. 
* ONNX versions: when including the model into c++, onnx did not support the opset version because the dynamo export works with a recent one. This was solved by working with a more recent version of onnx. However, the onnx  runtime, onnx version and optset version that work are not in the [compatibility table](https://onnxruntime.ai/docs/reference/compatibility.html). 

### Notes:
* Model initialization: in order to initialize the model only once and not per event this needs to be included in the initialization of the gaudi algorithm. 
* Finding onnx: the setup.sh is needed to add paths to point to the onnx installation. This is also the case when running outside of key4hep.
