Architecturally, this requires splitting the model into a *body* and a *head*, where the head is the task-specific network. During training, the weights of the body learn broad features of the source domain, and these weights are used to initialize a new model for the new task. Compared to traditional supervised learning, this approach typically produces high-quality models that can be trained much more efficiently on a variety of downstream tasks, and with much less labeled data.

![[Pasted image 20251222201326.png]]

**ULMFiT** introduced a general framework to adapt pretrained LSTM models for various tasks.
It involves three main steps:

*Pretraining*
Objective: predict the next word based on previous words. This task is referred to as *language modelling*. No labeled data is required. Can use sources like Wikipedia

*Domain Adaptation* 
Next step is to adapt the language model to the in-domain corpus (from Wikipedia to the IMDb corpus of movie reviews). This stage still uses language modelling but now the model has to predict the next word in the target corpus.

*Fine-tuning*
Language model is fine tuned with a classification layer for the target task