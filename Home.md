# Home #
## What is Genome2D: ##

Genome2D is a 2D framework written in ActionScript 3. The main reason for its creation was to leverage the new Stage3D APIs inside Flash Player 11 and AIR 3.x As it evolved the option to target older Flash Player/AIR version was added as well.

Genome2D is not trying to immitate Flash native display list but rather takes a different route, programmer can attach abstract nodes into render graph and plug components into the nodes that will define the actual functionality each particular node has. Its easy to sustain modularity in this component model when compared to inheritance model.

As already mentioned Genome2D itself is decoupled form the actual renderers this not only means that Genome2D is not dependant on Flash Player 11 it is also quite easily portable to other languages. The rendering is achieved through abstract layers, at the moment there are 2 renderers G2DStage3DContext (Flash Player 11/AIR3.x) and G2DBlittingContext (Flash Player 10/AIR2.x) For best performance always try to use G2DStage3DContext as it will leverage GPU acceleration.

Genome2D uses AS3Signals library from Robert Penner instead of Flash events model as signals proved to be way better than events when it comes to performance.

## Getting Started: ##

There is one main class in Genome2D and its name is Genome2D, at the moment its a singleton as there is no valid reason to have multiple instances of Genome2D running. Initialization of Genome2D is as simple as these 2 lines:

``Genome2D.getInstance().onInitialized.addOnce(onGenomeInitialized);``
``Genome2D.getInstance().init(stage, G2DStage3DContext);``