Welcome to the pyBlue wiki! Here I will try to give a concise overview of the important elements of the code and how I've gone about implementing them

The idea is that this is a python implementation of the IDL code used to concatenate multi-site time series written by [Steve](https://github.com/stevenhale) but with a few tweaks here and there. Mainly this comes in the way the input data is prepared in order to be run by this code; normally the daily residual files are used whereas in this code the individual station time series for a given amount of time (e.g. 1 year) are used instead.
