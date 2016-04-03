# Overview
The first version of Fugue would generally support a full-fledged implementation of [latent Dirichlet allocation](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation) (LDA) [1] by using collapsed Gibbs sampling [2] as the inference algorithm.

# Release Date
June, 2016.

# Features
Here, we list several major functionalities:

**Models**

LDA
* Train and test using collapsed Gibbs sampling
* Using "Estimate theta" method for computing perplexity in test documents. ([FG-M-6](https://github.com/PuzaTech/Fugue/issues/64)] [Section 5 of 6]
* Using multiple MCMC chains to average results. ([FG-M-6](https://github.com/PuzaTech/Fugue/issues/64)] [7]
* Slice sampling for hyper-parameter tuning ([FG-M-7](https://github.com/PuzaTech/Fugue/issues/57)) [4,5]
* Optimization for hyper-parameter tuning ([FG-M-1](https://github.com/PuzaTech/Fugue/issues/2)) [3]

**Utilities**
* Log-space sampling for Multinomial distribution ([FG-M-2](https://github.com/PuzaTech/Fugue/issues/54))
* Multinomial tests ([FG-M-4](https://github.com/PuzaTech/Fugue/issues/55))

# References
1. Blei, David M.; Ng, Andrew Y.; Jordan, Michael I (January 2003). Lafferty, John, ed. "**Latent Dirichlet Allocation**". Journal of Machine Learning Research 3 (4–5): pp. 993–1022.
2. Griffiths, Thomas L.; Steyvers, Mark (April 6, 2004). "**Finding scientific topics**". Proceedings of the National Academy of Sciences 101 (Suppl. 1): 5228–5235.
3. [Estimating a Dirichlet distribution](http://research.microsoft.com/en-us/um/people/minka/papers/dirichlet/)
4. [Hanna Wallach’s course note](http://people.cs.umass.edu/~cxl/cs691bm/lec08.html).
5. [Chapter 2 of Hanna Wallach’s dissertation](http://dirichlet.net/pdf/wallach08structured.pdf).
6. Hanna M. Wallach, Iain Murray, Ruslan Salakhutdinov, and David Mimno. 2009. **Evaluation methods for topic models**. In Proceedings of the 26th Annual International Conference on Machine Learning (ICML '09).
7. Viet-An Nguyen, Jordan L. Boyd-Graber, Philip Resnik: **Sometimes Average is Best: The Importance of Averaging for Prediction using MCMC Inference in Topic Modeling**. EMNLP 2014: 1752-1757