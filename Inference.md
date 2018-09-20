This page describes the steps necessary to include the goldilocks top tagger in an analysis workflow to identify semi-merged top quarks.


## Python

Using Keras, it is possible to reload the model used in the training to do inference.
You can predict outputs using [this](https://github.com/demarley/asimov/blob/master/python/foundation.py#L107) function in the Asimov class Foundation.

## C++

[LWTNN](https://github.com/lwtnn/lwtnn): Deep learning in C++ (use models generated from python tools in C++)
- `deepLearning.cxx`

A `std::map<std::string,double>` is created where the keys represent the different variables used in the training.
For each AK8, the map is filled with new values and the lwtnn tool predicts the DNN score.