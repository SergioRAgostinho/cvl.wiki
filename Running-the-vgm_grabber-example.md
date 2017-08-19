# Dependencies

From the mandatory list already described in the README.md you also need to ensure:
- TinyXML2
- nanoflann
- MATLAB

# Preparation

Navigate to the [VGM-Dataset: 6D Pose of Texture-less Objects (ICRA 2016)](https://www.iit.it/research/lines/visual-geometry-and-modelling/datasets/514-vgm-6d-pose-of-texture-less-objects-dataset) and download:
- [Code](https://pavisdata.iit.it/data/icra/code.tar.gz)
- Individual datasets:
    - [pistonrod](https://pavisdata.iit.it/data/icra/pistonrod0001.tar.gz) (93MB)
    - [screw](https://pavisdata.iit.it/data/icra/screw0001.tar.gz) (53MB)
    - [gear](https://pavisdata.iit.it/data/icra/gear0001.tar.gz) (77MB)
    - [nut](https://pavisdata.iit.it/data/icra/nut0001.tar.gz) (77MB)
    - [L-shape](https://pavisdata.iit.it/data/icra/Lshape0001.tar.gz) (167MB)
    - [pipe](https://pavisdata.iit.it/data/icra/pipe0001.tar.gz) (121MB)

If you follow the intended folder structure for running the original code from ITT, after extracting you should have a folder structure similar to the following:
```
vgm:
  - code:
    - class:
    - common:
    - conf:
      - gear0001.m
      - Lshape0001.m
      - nut0001.m
      - pipe0001.m
      - pistonrod0001.m
      - screw0001.m
    - extern:
  - data:
    - gear0001:
      - frames:
        - 00000001.jpg
        - 00000002.jpg
        - ...
      - gear0001.csv
      - gear0001.xcp
    - Lshape0001:
      - frames:
        - 00000001.jpg
        - 00000002.jpg
        - ...
      - Lshape0001.csv
      - Lshape0001.xcp
    - nut0001:
      - ...
    - pipe0001:
      - ...
    - pistonrod0001:
      - ...
    - screw0001:
      - ...
  - model:
  - README.txt
  - startup.m
``` 
The important detail here is to extract the each individual set data into the `data` folder.

# Running the example
If all dependencies are met, `cvl_examples_vgm_grabber` should have been built and are now in your build folder. Then is just a matter of running the binary with the following arguments for instance
```shell
$ ./cvl_examples_vgm_grabber <path_to>/vgm/data/Lshape0001/
Model Info:
vert: (16)
 125 1.53081e-14 4.84288e-06
 125 -150 4.84288e-06
 125 1.53081e-14 125
 125 -150 125
 115 1.40834e-14 -4.84288e-06
 115 -150 -4.84288e-06
 115 -5.96046e-05 10
 115 -4.76837e-05 0
 115 -150 10
 115 1.40834e-14 125
 115 -150 125
 115 -150 0
 7.15256e-05 5.96046e-06 10
 2.38419e-05 -3.57628e-05 0
 2.38419e-05 -150 0
 1.83697e-14 -150 10
edges: (24)
 0 1
 0 2
 0 4
 1 3
 1 5
 2 3
 2 9
 3 10
 4 5
 4 9
 5 10
 6 7
 6 8
 6 12
 7 11
 7 13
 8 11
 8 15
 9 10
 11 14
 12 13
 12 15
 13 14
 14 15

K:
3209.09       0 901.102
      0 3209.09 423.646
      0       0       1
      0       0       0
rvec: 0.223655 0.812368 -0.53855  2.89271
tvec:  128.833 -55.0492   2567.3       -0
width: 1292 height: 964
Reference points:
   0    0   50  150  150   50    0    0
```
Followed by the acquired video footage being overlayed with a wireframe of the model on top.

## Important Notice!

The `screw` dataset doesn't follow the same naming scheme for the captured images, as the one used with the other pieces. I have the impression that the original authors modified the filenames and uploaded that version by mistake, since you they even left the script which did that inside the folder... 

So in order to make it work like the other, you'll need to rename the images to respect the following format `%08d` like the the others.
