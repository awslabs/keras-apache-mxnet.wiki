**<< DRAFT >>**

# Keras-MXNet 2.1.6 Release Notes

## Highlights

1. Add [Apache MXNet](https://github.com/apache/incubator-mxnet/) backend support in [Keras 2.1.6](https://github.com/keras-team/keras/releases/tag/2.1.6).
2. Supports Convolutional Neural Network (CNN) and experimental Recurrent Neural Network (RNN) training and inference.
3. Supports high performance, distributed [Multi-GPU training](https://github.com/awslabs/keras-apache-mxnet/blob/master/docs/mxnet_backend/multi_gpu_training.md) of CNN and RNN networks.
4. Supports [exporting native MXNet Model from Keras-MXNet](https://github.com/awslabs/keras-apache-mxnet/blob/master/docs/mxnet_backend/save_mxnet_model.md) trained model. Enabling faster research with Keras interface and high performance, large scale inference in production with the native MXNet engine. You can use all language bindings of MXNet (Scala/Python/Julia/R/Perl) for inference on the exported model.
5. Add [Keras benchmarking utility](https://github.com/awslabs/keras-apache-mxnet/tree/master/benchmark#setup) for performing CNN and RNN benchmarks with standard networks and datasets. Supports benchmarking on CPU, one GPU and multi-GPU distributed training. 
6. Add [keras.utils.to_channels_first()](https://github.com/awslabs/keras-apache-mxnet/blob/master/keras/utils/np_utils.py#L55) for easy conversion of channels_last data to channels_first.
7. PyPi package for keras-mxnet. `pip install keras-mxnet`.

## Performance

1. Keras-MXNet shows significant improvement in performance with `channels_first` image_data_format. Performance drops with `channels_last` data format. [Tutorial](https://github.com/awslabs/keras-apache-mxnet/blob/master/docs/mxnet_backend/performance_guide.md#channels-first-image-data-format-for-cnn)
2. Keras-MXNet CNN benchmarks shows upto 3X performance improvement on GPUs. See [Benchmark Results](https://github.com/awslabs/keras-apache-mxnet/tree/master/benchmark) document for more details.
3. Keras-MXNet RNN support is experimental. Performance on CPU is known to be upto 2X slower ([Related issue](https://github.com/awslabs/keras-apache-mxnet/issues/99)). However, [performance on GPU](https://github.com/awslabs/keras-apache-mxnet/blob/master/benchmark/benchmark_result/RNN_result.md) shows upto 2X performance improvement.

## Unsupported Functionalities

1. RNN with Keras-MXNet is experimental and do not support `variable length inputs` and `unroll=False`. You need to pad input sequences to make it static length and provide `input_length` and set `unroll=True`. See [using RNN with Keras-MXNet tutorial](https://github.com/awslabs/keras-apache-mxnet/blob/master/docs/mxnet_backend/using_rnn_with_mxnet_backend.md) for more details.
2. Cross backend models are not supported. Training with TensorFlow backend and loading the Keras model with MXNet backend is not supported.
3. 18 Keras operators are not supported with MXNet backend. Update operators, symbolic gradient, local_conv1d, local_conv2d, higher order functions, other operator liks cumsum, cumprod, stack, ctc and more. See [Operators missing with MXNet backend Github Issue](https://github.com/awslabs/keras-apache-mxnet/issues/18) for more details.
4. Sparse Tensors are not supported with MXNet backend in this release.
5. Unsupported [keras/examples list](https://github.com/awslabs/keras-apache-mxnet/issues/79).

## Known Issues

1. MXNet backend performance significantly drops with `channels_last` image_data_format. It is highly recommended to user `channels_first` image_data_format. See [performance guide](https://github.com/awslabs/keras-apache-mxnet/blob/master/docs/mxnet_backend/performance_guide.md#channels-first-image-data-format-for-cnn) for more details.
2. MXNet backend do not support `boolean`. For example, `in_topk` operator with MXNet backend uses `0/1` instead of boolean. [Issue](https://github.com/awslabs/keras-apache-mxnet/issues/17)
3. `depthwise_conv2d` supports `depth_multiplier=1` only. [Issue](https://github.com/awslabs/keras-apache-mxnet/issues/100)
4. `separable_conv2d` supports `stride=(1,1)` and `depth_multiplier=1` only. [Issue](https://github.com/awslabs/keras-apache-mxnet/issues/100)
5. LSTM layer fails if dropout is used. [Issue](https://github.com/awslabs/keras-apache-mxnet/issues/60)
6. Models with Custom Loss are not serializable. [Issue](https://github.com/awslabs/keras-apache-mxnet/issues/25)

## Contributions

Thanks to all the contributors for their contributions in this release:
@sandeep-krishnamurthy, @jiajiechen, @karan6181, @roywei, @kalyc

Thanks to [Keras1.2-MXNet](https://github.com/dmlc/keras) contributors @howard0su, @yajiedesign, @piiswrong, @kevinthesun.

## Other Resources and Getting Started

1. Keras-MXNet installation guide - https://github.com/awslabs/keras-apache-mxnet/blob/master/docs/mxnet_backend/installation.md
2. Using multi-gpu distributed training - https://github.com/awslabs/keras-apache-mxnet/blob/master/docs/mxnet_backend/multi_gpu_training.md
3. Performance tuning guide for Keras with MXNet backend - https://github.com/awslabs/keras-apache-mxnet/blob/master/docs/mxnet_backend/performance_guide.md
4. Export MXNet Model from Keras-MXNet - https://github.com/awslabs/keras-apache-mxnet/blob/master/docs/mxnet_backend/save_mxnet_model.md
5. Using RNN in Keras-MXNet. Limitations and workarounds - https://github.com/awslabs/keras-apache-mxnet/blob/master/docs/mxnet_backend/using_rnn_with_mxnet_backend.md
6. Keras-MXNet benchmark results - https://github.com/awslabs/keras-apache-mxnet/tree/master/benchmark