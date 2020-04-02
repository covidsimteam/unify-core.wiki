# SIMPLIFIED TECHNICAL SUMMARY

The **SEIR model** is an established model with abundant sources of introduction and globally widespread adoption. Our novel model, adapted from [[L. Buzna  et. al. Physical Review E 75, 056107 (2007)]](https://journals.aps.org/pre/abstract/10.1103/PhysRevE.75.056107) works in coordination with this model. It predicts the spread of disease in networks of communities that can access each other by road and air transport systems whereas SEIR model is applied at the intra-node level.

It consists of a graph with N nodes ![x1xn](https://s0.wp.com/latex.php?latex=%5C%7Bx_1+...+x_N%5C%7D&bg=ffffff&fg=000000&s=0&zoom=1) and R links which connect xi to xj. The overall health of nodes (e.g. cities or villages) evolves in time. Initially, at time t=0, we assume all nodes are at state ![xi0=0](https://s0.wp.com/latex.php?latex=x_i%280%29%3D0&bg=ffffff&fg=000000&s=0&zoom=1). This represents the normal functioning of the nodes. This functioning is disturbed when the neighboring nodes encounter some disturbances, resulting in ![xit>0](https://s0.wp.com/latex.php?latex=x_i%28t%29+%3E0&bg=ffffff&fg=000000&s=0&zoom=1),which signifies a diseased node. However, these nodes have the so-called ‘threshold parameter’, which can be tuned by changing i. The interaction of a node with neighboring nodes is modeled by the following coupled differential equations:

![eqn](https://i.imgur.com/WdFJ74G.png)            -(1)

Equation (1) is similar to the model of [Buzna et al. 2007] but is not the same.  The first term in it represents the ability of a node to heal itself once it is diseased. However, the second term has been modified by introducing the Gauss error function, and represents the net affect towards a node i due to the disturbances from the neighboring nodes. The healing rate is denoted by ![1/τi](https://s0.wp.com/latex.php?latex=1%2F%5Ctau_i+&bg=ffffff&fg=000000&s=0&zoom=1).

- ![fOj=(aOj)/(1+bOj)](https://s0.wp.com/latex.php?latex=f%28O_j%29+%3D+%28a+O_j%29%2F%281%2Bb+O_j%29+&bg=ffffff&fg=000000&s=0&zoom=1) function reflects the robustness of a node to external disturbances, 
- ![Oj](https://s0.wp.com/latex.php?latex=O_j+&bg=ffffff&fg=000000&s=0&zoom=1) is the out-degree of node ![xj](https://s0.wp.com/latex.php?latex=x_j+&bg=ffffff&fg=000000&s=0&zoom=1) 
- ![mji](https://s0.wp.com/latex.php?latex=M_%7Bji%7D+&bg=ffffff&fg=000000&s=0&zoom=1) s the flow volume of a link connecting i to j. 
- Finally, we have parameter ![tji](https://s0.wp.com/latex.php?latex=t_%7Bji%7D+&bg=ffffff&fg=000000&s=0&zoom=1) which reports the time-delay in disease-spread.


The above parameters e.g.  for degrees and  robustness of a node, healing factor, weights of each edge need to be refined with further data from reliable sources.

Further details about this model can be found on [Manish's site](https://manishjt.com/2018/01/13/first-blog-post/).

Manish J Thapa can be contacted for further details at manish.thapa @ phys.chem.ethz.ch
