This describes the general features/requirements contributing to a "quality score" for future pRNG implementations usable in simulation across host/accelerators. The content can be also used to create a "master" issue for specific pRNG implementation tasks.

As a general remark, simulation on GPU will exploit track-level parallelism, expected to deal with O(10<sup>6</sup>6 - 10<sup>7</sup>) tracks concurrently. Each track is undergoing stochastic physics processes, sampled using random number sequences. A general requirement is that these sequences are non-overlapping across the batch of events produced by a given simulation. In addition to that, these sequences must have good statistical qualities, i.e. de-correlation properties demonstrated by passing crush-resistant tests such as DIEHARD or BigCrush. 

* Both the pRNG period and statistical quality are essential criteria for selecting a good candidate for GPU porting (to be quantified)

An important feature is the sequence reproducibility on host versus device. This is a pre-requisite for validating the implementation of stochastic algorithms in single threaded mode across host/device. 

* This implies that the implementations have to be numerically compatible host/device (same or compatible source code) and produce identical sequences when starting from an arbitrary seed.

... to be continued ...


