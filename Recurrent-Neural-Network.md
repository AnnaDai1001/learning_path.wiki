### Hidden Layers -> Hidden Cells (Time Sequence) -> Hidden Units
Most LSTM/RNN diagrams just show the hidden cells but never the units of those cells. Hence, the confusion. Each hidden layer has hidden cells, as many as the number of time steps. And further, each hidden cell is made up of multiple hidden units, like in the diagram below. Therefore, the dimensionality of a hidden layer matrix in RNN is (number of time steps, number of hidden units).

![](https://github.com/AnnaDai1001/learning_path/blob/master/RNN_hidden_units.jpg)

A very comprehensive introduction to LSTM here: https://www.kaggle.com/thebrownviking20/intro-to-recurrent-neural-networks-lstm-gru
![](https://miro.medium.com/max/4800/0*LyfY3Mow9eCYlj7o.)




