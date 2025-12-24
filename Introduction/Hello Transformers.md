![[Pasted image 20251221220930.png]]

A weakness for this `encoder-decoder` is that the final hidden state of the transformer creates an *information bottleneck* since it has to represent the meaning of the whole input - this is challenging in long sequences where info at the start of the process might be lost in this process

## Attention Mechanism
Idea behind attention is to produce a *hidden state* at each step that the decoder can then reference, however since using all the states at the same time can be a bottleneck, here is where we use attention - **which lets decoder assign different amounts of weight or attention to each encoder state at every decoding timestep** 

![[Pasted image 20251222194246.png]]

By focusing on which input tokens are relevant at **each timestep**, these attention-based models are able to learn nontrivial alignments between words in a generated translation and those in a source sentence. 

Although attention enabled the production of much better translations, there was still a major shortcoming with using recurrent models for the encoder and decoder: **the computations are inherently sequential and cannot be parallelized across the input sequence.** (since to compute the hidden state at time step t, the model first must compute step t-1)

With the **transformer**, a new modelling paradigm was introduced: dispense with recurrence altogether, and instead rely on a special form of attention called **self-attention** - basic idea is to allow attention to operate on *all the states in the same layer* of the neural network. 

![[Pasted image 20251222200423.png]]
The figure shows encoder and decoder that have their own self-attention mechanism, **whose outputs are fed to a fast-forward neural-networks**. This architecture can be trained much faster than recurrent models.

