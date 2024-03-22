# PZxZ

https://openreview.net/forum?id=5wOtWHS0wW

## Summary:

This paper explores the potentials of next-frame prediction in the field of computer vision (video). The author first trains models on the task of generative video predictions, followed by several probing tasks that rely on the features from the pretrained models. Experiments show that the pretrained models have the ability to generate features that can potentially describe the physical constants.

## Strength

- Without explicit labels for some physics “laws”, such as the gravity, the author shows that models pretrained on the next-frame prediction task could “understand” the underlying physical constants.
- The method is verified on 6 different domains.
- The author provides a reasonable way to demonstrate the effectiveness for the probing tasks.

## Weakness

- This paper is technically limited. No novel model or algorithm is included.
- While there are many available datasets that describing the physical phenomenon as mentioned in following “Limitation” part, the dataset and scenarios in this paper are quite simple and only include limited objects and interactions. And only the mass and gravity are selected as the targets for predictions.
- The potential understanding provided by the next-frame prediction task seems less significant and can only be used to predict simple physics properties, leading to limited applications in other tasks.

## Questions:

- What is the difference between the “patch transformer” and SegFormer? Do they only differ in the input format?
- Will the resolution of the images have influence on the performance of next-frame predictions, and further affect the probing tasks?
- If possible, could the author provide some video demos to show the performance of the video predictions? The videos can better illustrate the accumulated errors for the physical dynamics. Accurate dynamics are the pre-conditions for further estimating the physics properties, such as the mass and gravity.
    
## Limitations:

- Since the datasets are very simple, few physics properties are verified in the probing tasks, such as the mass and gravity in this paper, leading to limited applications and contributions to other potential tasks. There are many different datasets that could be used for the experiments. For a simple example, one can render the data mentioned in DPI-Net [1] for generative video predictions. The datasets include more complex interactions and physics properties, such as the interactions among the fluid particles and the attribute of viscosity. Blender [2] can also customize the physics properties to simulate different physics phenomenon such as collisions between rigid balls and walls, and collisions between fluid and rigid objects.
- The power of next-frame prediction seems limited in understanding the potential physics properties. The author may also compare models that are directly trained using the ground truth physical constants to demonstrate the effectiveness of the abilities of next-frame prediction.
    From the qualitative results in Figure 7, the errors accumulated dramatically in terms of physics dynamics. Only 20 frames of future states are predicted, which is relatively short-term predictions. A reference about the length of dynamics sequence can be found in DPI-Net [1], which can rollout 100+ frames for more complex scenarios.

-  [1] Learning Particle Dynamics for Manipulating Rigid Bodies, Deformable Objects, and Fluids. Li et al. ICLR2019
- [2] https://www.blender.org/

| Category | Score |
| -------- | ----- |
| Ethics Flag | No |
| Soundness | 2: fair |
| Presentation | 2: fair
| Contribution |  1: poor
| Rating |  3: Reject: For instance, a paper with technical flaws, weak evaluation, inadequate reproducibility and incompletely addressed ethical considerations.
| Confidence |  4: You are confident in your assessment, but not absolutely certain. It is unlikely, but not impossible, that you did not understand some parts of the submission or that you are unfamiliar with some pieces of related work.
Code Of Conduct|   Yes

-------------------------------

# Response

> No novel model or algorithm is included.

Of course no novel model or algorithm is included - the novelty is in evaluation whether the concept of next-frame prediction is useful as a pretraining task akin to language modelling for inducing physics knowledge. Not every paper has to have some super fancy algorithm you wally.