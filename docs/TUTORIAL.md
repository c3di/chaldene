# Tutorial: building a particle-counting workflow

This tutorial walks through a complete image-processing workflow in Chaldene: counting glass beads in a scanning electron microscopy image. The workflow is in the repository example `use_cases/2. particle counting/p1_particle_counting.ipynb`, and the same steps are described here so you can rebuild it yourself.

## The authoring actions

![Authoring actions in Chaldene](assets/authoring-actions.png)

The figure shows the basic actions on the same particle image: searching for and adding a node, a message when a connection is invalid, adjusting a range with a widget, and branching to a second node. A supplementary video demonstrating these interactions is available at <https://youtu.be/xu5FFn5Igi4>.

## The particle-counting workflow

The input is the image `particle.png` in the same folder (glass beads, scanning electron microscopy; image from MicroVision Laboratories, used with permission). The example counts the beads in about fifteen minutes. It does not require an optimal solution.

1. **Read image.** Add a read image node that loads the image as grayscale.
2. **Threshold.** Add a threshold node. Set its range to 0.31 to 0.91 with the widget, and watch the preview to see which particles remain.
3. **Remove small objects and small holes.** Remove objects smaller than 64 pixels to remove noise, then remove holes with an area of 76 pixels inside the particles. Add and connect each node in the same way.
4. **Split touching objects.** Add a split touching objects node with sigma 3 to separate particles that touch.
5. **Erode.** Add two binary erosion nodes to shrink the particles to cores.
6. **Segment.** Add a watershed segmentation node with granularity 0.1 to assign each pixel to one particle.
7. **Summarize.** Add a summary node to report the count.
8. **Branch for comparison (optional).** The output of the first erosion can also feed a second watershed node. In the repository example this branch is not used for the count. It is kept to compare with the first segmentation, which is the same kind of branch the figure shows for a second node.

The stored output of the repository example reports 408 segments with an average area of 173.9 pixels. The count was not checked against a manual count, so the example shows how the workflow is built and recorded, not how accurate it is.

## A second example: grain size measurement

The grain-size example in `use_cases/1. grain_size_measurement/` asks you to determine the size of individual grains in a micrograph. The workflow thresholds the grain-boundary image, removes small objects, inverts the image so that grains become regions, splits touching grains, removes small objects again, applies watershed segmentation, and summarizes the segments. The stored output reports 155 grains with an average area of 1904.4 pixels. The segments are written to a CSV file and an image next to the notebook.

## Where the workflow is stored

The workflow graph, its settings, and the outputs are saved in the notebook. Running the notebook again reruns the workflow.
