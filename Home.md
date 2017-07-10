Welcome to the Dynamic-Memory-Networks-in-TensorFlow wiki!

Useful Links:

https://github.com/YerevaNN/Dynamic-memory-networks-in-Theano/blob/master/dmn_batch.py
https://github.com/suriyadeepan/rnn-from-scratch/blob/master/lstm.py
https://github.com/suriyadeepan/practical_seq2seq/blob/master/seq2seq_wrapper.py
https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/legacy_seq2seq/python/ops/seq2seq.py
http://suriyadeepan.github.io/2016-06-28-easy-seq2seq/
https://github.com/chiphuyen/tf-stanford-tutorials/blob/master/assignments/chatbot/model.py
https://github.com/tensorflow/models/blob/master/tutorials/rnn/translate/translate.py
https://github.com/ShubhangDesai/tf-rnn-encoder-decoder/blob/master/rnn/seq2seq_custom.py
https://rdipietro.github.io/tensorflow-scan-examples/
https://github.com/tensorflow/models/blob/master/street/python/decoder.py
http://r2rt.com/recurrent-neural-networks-in-tensorflow-ii.html
http://www.wildml.com/2015/10/recurrent-neural-network-tutorial-part-4-implementing-a-grulstm-rnn-with-python-and-theano/
https://medium.com/@erikhallstrm/hello-world-rnn-83cd7105b767
https://r2rt.com/styles-of-truncated-backpropagation.html
http://opt-ml.org/papers/OPT2015_paper_25.pdf
https://github.com/sherjilozair/char-rnn-tensorflow/blob/master/model.py
http://sebastianruder.com/optimizing-gradient-descent/index.html#batchnormalization

http://programtalk.com/vs2/python/5185/deep-summarization/models/gru_stacked_simple.py/

https://www.tensorflow.org/api_docs/python/tf/contrib/rnn/GRUCell

https://github.com/tensorflow/tensorflow/blob/r1.1/tensorflow/contrib/rnn/python/ops/core_rnn_cell_impl.py
https://github.com/tensorflow/tensorflow/blob/r1.1/tensorflow/contrib/legacy_seq2seq/python/ops/seq2seq.py

* 26 May 2017: I found that the strong supervision code has bug so it does not work at all
* 27 May 2017: I found a bug in loading shuffled data
* 07 Jun 2017: answer not lower case
* 21 Jun 2017: word2vec truncated due to not specifying dtype
* 21 Jun 2017: dmn_test.py and dmn_train.py determine dimension differently
* 21 Jun 2017: <eos> embedding is not initialised as zero
* 10 Jul 2017: writer.add_summary(summary, global_step) use 0 as global_step if run with restore

TODO remove shuffle before train/valid split