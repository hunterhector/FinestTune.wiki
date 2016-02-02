## Requirements
1. [Keras](http://keras.io/)
2. [Theano](https://github.com/Theano/Theano)
3. [Gensim](https://radimrehurek.com/gensim/install.html)

## Potential Issues

### PyDot problem
One may face the following problem while running:
> Couldn't import dot_parser, loading of dot files will not be possible.

The simplest fix should be:

    pip install pydot2

Other workarounds can be read from [this](http://stackoverflow.com/questions/15951748/pydot-and-graphviz-error-couldnt-import-dot-parser-loading-of-dot-files-will#comment50233024_31108120) StackOverflow page.