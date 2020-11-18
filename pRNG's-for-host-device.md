This describes the general features/requirements contributing to a "quality score" for future pRNG implementations usable in simulation across host/accelerators. The content can be also used to create a "master" issue for specific pRNG implementation tasks.

### Period and statistics quality
As a general remark, simulation on GPU will exploit track-level parallelism, expected to deal with O(10<sup>6</sup> - 10<sup>7</sup>) tracks concurrently. Each track is undergoing stochastic physics processes, sampled using sequences of random numbers (variates). A general requirement is that these sequences are non-overlapping across the batch of events produced by a given simulation. In addition to that, these sequences must have good statistical qualities, i.e. de-correlation properties demonstrated by passing crush-resistant tests such as DIEHARD or BigCrush.

* Both the pRNG period and statistical quality are essential criteria for selecting a good candidate for GPU porting (to be quantified)

### Repeatability
An important feature is the sequence repeatability on the same hardware configuration, allowing to reproduce the same sequence when starting from the same seed. In addition to this, for the heterogenous use case we need repeatability of the same sequence on both host and device. This is a pre-requisite for reproducibility of results per algorithm across host/device.

* Repeatability host/device implies that the implementations have to be numerically compatible (same or compatible source code) and produce identical sequences when starting from an arbitrary seed.

### State size
pRNG's use an internal state S<sub>n</sub> to produce a single variate, which is advanced then to S<sub>n+1</sub>. In a scenario aiming for reproducible simulation, each track has to store such a state to produce an independent and reproducible _stream_ of variates. The state size becomes very important if handling millions of tracks concurrently on the GPU.

* For similar pRNG performance, the version having smaller state size is to be favoured. Generators having the state more than (100?) bytes are prohibitive for the GPU use case.






... to be continued ...
