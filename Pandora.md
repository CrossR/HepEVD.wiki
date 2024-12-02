# Pandora + HepEVD Helpers

## Override `VisualMonitoringAlgorithm`

Once all setup, there is two main ways to use HepEVD. The first and simplest is to replace the existing `VisualMonitoringAlgorithm.cc` file
in `LArContent` with a version that removes all the ROOT-based EVD and replaces it entirely with HepEVD.

A copy of this edited `VisualMonitoringAlgorithm.cc` lives [here](https://gist.github.com/CrossR/0171f872a18a761dbec50e34a1c5b3ae) and
can replace the existing algorithm.

With this edited, then `LArContent` re-built, the event display should work with existing XML files.

You may want to add in `<DisplayEvent>false</DisplayEvent>` to each of the `VisualMonitoring` calls in the XML, except the last one,
so that the reconstruction only pauses at the end, rather than after every event display.

This file is also a decent example of how to add the various objects to the event display (calo hits, PFOs, markers, MC hits...).

## Custom Visualisation

The other option is to include HepEVD manually, to visualise custom things, add scores to hits, etcetc.
This should work alongside the `VisualMonitoring` method outlined above, but in that case, you probably won't want
to manually call `startServer` at any point.

First, we need to include HepEVD in whatever Pandora file or files you are interested in visualising.
It is recommended to include the Pandora helpers too,
but it isn't technically required, just means you will need to manage the server state and build all the HepEVD objects yourself.

You can look at the `examples/basic.cpp` for something that does that, but it is more difficult to use the server across functions / files like that.

```cpp
#define HEP_EVD_PANDORA_HELPERS 1
#include "hep_evd.h"
```

Now the Pandora helpers and core HepEVD code can be used inside algorithms. As stated in the last point, managing your own server instance and state is a bit of a pain (you'd need to pass it around, or make it global and what not), whereas the helpers deal with all that for you. To use the helpers, there is 3 main steps, outlined below:

```cpp
// First, and most importantly, a Geometry needs registering.
// Without a geometry, no other commands will run.
// It is safe to call this multiple times, but the geometry wont update after the first call.
HepEVD::setHepEVDGeometry(this->GetPandora().GetGeometry());

// Next, we want to register something to actually render.
// We could render 2D hits by passing in a CaloHitList (with an optional string label)
HepEVD::addHits(pCaloHitList);

// Clusters with a ClusterList (with an optional string label)....
HepEVD::addClusters(&clusterList);

// MC Information, by passing in both a pandora::Algorithm and MC list to load...
HepEVD::showMC(*this, listName);

// Or render out PFOs by passing a PFOList
HepEVD::addPFOs(this->GetPandora(), pPfoList);

// Or visualise the input for a UNet operation...
LArDLHelper::TorchInput input;
PixelVector pixelVector;
CaloHitToPixelMap caloHitToPixelMap;
this->MakeNetworkInputFromHits(*pCaloHitList, view, driftMin, driftMax, wireMin[view], wireMax[view], input, pixelVector);
HepEVD::addDLTensorImage<float>(input, listName + "_Input");

// And then later view the output (after running argmax etc):
auto classes{torch::argmax(output, 1)};
HepEVD::addDLTensorImage<int64_t>(classes, listName + "_Output");

// You can look at examples/basic.cpp for ideas on rendering custom markers (points, lines, rings).
// This would let you more easily add say candidate vertices to a plot.

// There is also some basic capabilities for assigning arbitrary scores to hits/particles, which
// can then be coloured in the EVD. This can be achieved by first requesting the map from Pandora
// calo hits to HepEVD hits.
//
// This map is filled in every time you pass over hits (i.e. via HepEVD::addHits).
HepEVD::PandoraHitMap* caloHitToEvdHitMap = HepEVD::getHitMap();

// Once you have the map, you can then simply assign values to the hits by passing over a dictionary
// of type std::pair<std::string, double>.
for (const CaloHit *pCaloHit : *pCaloHitList)
{
    const double scoreForHit = scores[pCaloHit];

    caloHitToEvdHit->at(pCaloHit)->addProperties({
        {"VertexScore", scoreForHit},
        {"PDG", someMCLookupMap[pCaloHit]},
    });
}

// Finally...when you want to run the actual EVD, start the server.
// You probably don't want this if you are using a custom VisualMonitoring
// too...
HepEVD::startServer();

// Instead of always starting the server, you can also save the current
// state and choose which state to show in the WebUI.
// To achieve this, instead of calling startServer, instead save the state.
// This will save the current state and start a new one.
HepEVD::saveState("Vertexing");

// Saving the state can optionally be given a minimum size as well, such that
// the event display will start up automatically, once at least N states are reached.
// This isn't needed if you know you are calling the event display via VisualMonitoring
// with DisplayEvent set to true somewhere.
HepEVD::saveState("Vertexing", 5);
```

These 3 steps will include HepEVD in your build, add some objects to it, and start it. From there, normal SSH port forwarding instructions
can be used to access the event display, if it's running on a remote machine. If it's on a local machine, or port forwarding is setup, you can then just visit the URL it says in a browser.

The code in [`pandora_helpers.h`](https://github.com/CrossR/hep_evd/blob/main/include/pandora_helpers.h) should give you an idea of what capabilities are easily available, including how to set cluster level properties, MC hits and a bit more.