# Building intuition about Variational Autoencoders

This write-up is going to be an amalgamation of many experiments designed to help build intuition about the latency space repesentations of Variational Autoencoders (vaes)... What are they learning and why? 

### Description

For now, there is one directory called `synthetic_data`. This is the file that will contain all of the different experiments. I have each experiment in a self contained directory. Everything necessary for each experiment is in that folder. This means there are redundant files copied from one folder to the next. This may seem inefficient, however eventually we will have many, many experiments where we may want to modify the vae itself, or just the data the vae learns from, or both. In these cases, the vae library used in one experiment will be different from another experiment. In anticipation of this, I have structured the directory in the following way (A thorough description follows)

- synthetic_data/
  - single_gaussians_sizes=1_locs=2/
    - vae.py
    - run_experiments.py
    - data/
      - dataGen.py
    - experiments
      - latency_dim=1
        - enc=500-500_dec=500-500_epochs=3_batches=100_opt=adam_learnRate=0.0001/
          - latency_space_while_training/
        - enc=1000-500_dec=500-1000_epochs=5_batches=250_opt=adam_learnRate=0.00001/
      - latency_dim=2
        - ...
  - single_gaussians_sizes=2
    - vae.py
    - run_experiments.py
    - data/
      - dataGen.py
    - experiments
      - latency_dim=1
        - enc=500-500_dec=500-500_epochs=3_batches=100_opt=adam_learnRate=0.0001/
          - latency_space_while_training/
        - enc=1000-500_dec=500-1000_epochs=5_batches=250_opt=adam_learnRate=0.00001/
      - latency_dim=2
        - ...
  - ... etc
  
  
### single_gaussians_sizes=1_locs=2/
The first folder names (i.e. single_gaussians_sizes=1_locs=2) describe the type of data everything in that directory will be operating on. This seemed most logical to me as the type of data is the starting point for thinking about what vaes and their modified cousins will learn. 

### vae.py
Each data folder name will have one of these (at least one). This is the vae library that will be operating on the data. We may have different vaes operate on the same data. In which case we will likely need to add an entire subdirectory for the experiments for each vae architecture.

### run_experiments.py
This is going to be the driver file. This is where you can specify all the parameters of the chosen vae. For example, the number of layers, nodes, or dimensionality of the latency space. You can also specify the optimizer, batch size, and so on. The important settings you choose will be written out later on the the experiments directory when results are made.

### data/
This is where the data is created. There is one file called `dataGen.py` that will create the synthetic data. This is where most of the efforts are focused at the beginning of these experiments. We will want to make slight modifications to the synthetic data and see how it alters what the vae learns. In addition, I try to create visualizations of what the data looks like for ease of reference. Sometimes I'll just create png images, or maybe I'll make a quick animation.

### experiments/
Here we store all of the individual experiments. I organize them by lantency dimension first, and then each experiment is in its own file with a verbosely descriptive filename. In each of these files, for example `enc=500-500_dec=500-500_epochs=3_batches=100_opt=adam_learnRate=0.0001` there will be all of the tensorflow meta data files necessary to load the model after it has been trained and, most importantly, all of the figures during training are saved here in the file `;atency_space_while_training`. This is where we look at the results and begin to build intuition about how vaes learn.


Eventually, I will make this a repo of the cilab on github, but for now it will remain my own private repo. In that case, please just clone and make pull requests like usual until we add it to the cilab repo.

We will continue to add more to this as needed. 