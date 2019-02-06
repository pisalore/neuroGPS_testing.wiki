![A mouse whole-brain image acquired by Confocal Light Sheet Microscopy (CLSM).](https://user-images.githubusercontent.com/38066025/52339242-dc916100-2a0c-11e9-931f-437b6837eda7.png)
_A mouse whole-brain image acquired by Confocal Light Sheet Microscopy (CLSM)._

NeuroGPS is an algorithm that locates neurons in 3D micriscopic images of brain. The idea is to test the accuracy of this algorithm with 3D microscopic stack of images of different areas of a mouse brain. This work is done to understand if it will be possibile to make a complete human brain scan with algorithm that automatically locates neurons, with all the benefits that it could bring out to medical research.
For testing the accuracy of the algorithm the idea is to compare the output of NeuroGPS for a stack with the corresponding ground truth, a marker file where all neurons have been annotated by an expert predictor.
In these wiki pages it is explained how to:
- create a 3D image from a stack of 2D images using Fiji to obtain the dataset;
- find neurons with NeuroGPS in a 3D stack of microscopic images of mouse brain areas;
- adapt the NeuroGPS output to the ground truth marker files;
- calculate the F1-score thanks to Python code, comparing the Ground Truth markers and the NeuroGPS outputs.

> In the repository it's presented the code and the material for the tests. It's required Python 3.7.

Here's a paper that describe in detail the ideas behind the implementation of NeuroGPS: [NeuroGPS: automated localization of neurons for brain circuits using L1 minimization model](https://www.nature.com/articles/srep01414)