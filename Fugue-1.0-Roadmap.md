# Overview
The first version of Fugue would generally support a full-fledged implementation of [latent Dirichlet allocation](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation) (LDA) [1] by using collapsed Gibbs sampling [2] as the inference algorithm.

# Features
Here, we list several major functionalities:

**Models**

LDA
* Train and test using collapsed Gibbs sampling
* Slice sampling for hyper-parameter tuning ([FG-M-7](https://github.com/PuzaTech/Fugue/issues/57))
* Optimization for hyper-parameter tuning [3] ([FG-M-1](https://github.com/PuzaTech/Fugue/issues/2))

**Utilities**
* Log-space sampling for Multinomial distribution ([FG-M-2](https://github.com/PuzaTech/Fugue/issues/54))
* Fast random number generation ([FG-M-3](https://github.com/PuzaTech/Fugue/issues/7))
* Multinomial tests ([FG-M-4](https://github.com/PuzaTech/Fugue/issues/55))

# References
1. Blei, David M.; Ng, Andrew Y.; Jordan, Michael I (January 2003). Lafferty, John, ed. "**Latent Dirichlet Allocation**". Journal of Machine Learning Research 3 (4–5): pp. 993–1022.
2. Griffiths, Thomas L.; Steyvers, Mark (April 6, 2004). "**Finding scientific topics**". Proceedings of the National Academy of Sciences 101 (Suppl. 1): 5228–5235.
3. [Estimating a Dirichlet distribution](http://research.microsoft.com/en-us/um/people/minka/papers/dirichlet/)