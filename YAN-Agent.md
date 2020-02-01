YAN is designed to be very effective in real time reasoning and control tasks, and will be used for robotic applications as well.

The core architecture here follows the idea that combining Convolutional Neural Network based trackers with NARS allows to combine key state-of-the-art advances from both the Reasoning and Neural Network domain, the picture is quite simple:

![YAN Agent](https://user-images.githubusercontent.com/8284677/73588683-fa7c8f00-44c3-11ea-92df-5d5a8df032e8.png)

So a YAN agent will use CNN-based detectors or trackers for perception, to extract objects, and semantic properties, and build spatial relationships among the objects. Also it will receive events from simpler sensors which encode their results into Narsese similar like in the LazyMiner project (see https://groups.google.com/forum/#!topic/open-nars/B-IjA4uQ8wE). Since YAN is a NARS, the system can be started with a seed knowledge open for revision, making it very useful for various applications.

For a prototype implementation of the CNN side see my following Deep Learning work which concentrated on drawings, but this will need to be extended to real video input at some point: https://github.com/patham9/CNN_NARS_Shapeset_QA
There is also a proprietary tracker with which a NARS was used for visual reasoning in real video input as can be tried in: https://github.com/opennars/opennars-applications




