This page describes the training procedure for the goldilocks top tagger.  
Follow these instructions to replicate the training procedure for any myriad of reasons (different physics objects, definitions, working points, samples, etc.).

There are two steps needed to perform training in Goldilocks.

## Ntuple Production

Using the CMSSW and C++ environment, Goldilocks is used to prepare ntuples specifically for training.
The input ntuples are flat ntuples prepared by the SUSY group.
The flat ntuples from C++ framework can be passed 
into the python framework using [uproot](https://github.com/scikit-hep/uproot).  

The two languages are used because of the tools available in their respective ecosystems: 
C++ (speed, ROOT libraries) & Python (advanced ML tools).

- `bin/run_training.cxx`
- `src/miniTree.cxx`
- `src/histogrammer4ML.cxx`




## Training

Asimov + HEP Plotter

### Python:

Flat ntuples can be used as inputs for the training.  
The uproot package can load information from the ROOT file
into a Pandas dataframe that is then easily used in the framework.

- `python/runDeepLearning.py`
- `python/deepLearning.py`
- `python/deepLearningPlotter.py`