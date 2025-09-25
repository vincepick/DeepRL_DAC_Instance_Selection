# README

Project Title: Instance Selection for Deep Reinforcement Learning in Dynamic Algorithm Configuration Contexts

## Background

Many algorithms have hyperparameters that can be tuned to improve performance, boosting train-
ing efficiency and allowing for a more generalizable end result. Dynamic Algorithm Configuration
(DAC) is an approach that involves adapting these parameter values automatically during running.
This is often achieved through deep reinforcement learning, where a mapping is learned from the
current state of the algorithm to the best parameter value for each state during its execution.

Reinforcement learning is an approach within machine learning, in which an agent learns to make
decisions in an environment to maximize total reward. It has been shown to be very effective in
many circumstances, but struggles to remain generalizable across different problem instances.

Curriculum learning [Bengio et al., 2009] is the idea that an agent’s training can be improved
by training it on instances in an ordered sequence (the instance curricula). This involves initially
introducing the agent to easier instances, then progressively training it on more difficult instances,
and has been shown to improve training and generalization performance [Dendorfer et al., 2020].

Self-paced learning [Kumar et al., 2010] expands on the idea of curriculum learning, aiming to
generate instance curricula utilizing the agent’s own progress markers. This makes curriculum
learning more applicable in practice, by preventing the need for an existing external ”grading” of
instance difficulties.

Self-Paced Context Evaluation for Contextual Reinforcement Learning (SPACE) is an implemen-
tation of self-paced learning, introduced in [Eimer et al., 2021]. The paper demonstrated that
SPACE allowed for more efficient training, a more generalizable result, and avoided falling short in
areas where other self-paced methods (such as SPDRL) did, such as focusing too heavily on hard
instances.


## Project 
This project will investigate the effectiveness of using SPACE to generate the instance curricula,
during the training of deep-RL algorithms in DAC contexts. This will involve work across numerous
research fields (DAC, Deep RL, Self-Paced Learning), and provide insight into the development of
robust and sample-efficient DAC methods.

This will involve in-depth research and a literature review to establish sufficient background, fol-
lowed by identifying a suitable DAC scenario in which to integrate SPACE. Once integrated, the
effectiveness of SPACE can then be evaluated using suitable benchmark metrics.
