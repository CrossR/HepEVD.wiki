# LArSoft + HepEVD Helpers

HepEVD is mostly written to be project-agnostic, so it should work anywhere that the required information can be passed over.
However, there are some basic helpers to populate HepEVD with event data, and manage the server state using LArSoft objects.

## Installation

First, setup the codebase.

Follow the basic installation instructions: `git clone` the repo, then `cd` inside and run the setup script with `./get_extern_deps.sh`.

Update the `CPLUS_INCLUDE_PATH`, so your build tool can find HepEVD. Since the project is header-only, no changes are needed in the actual build files.

```
export CPLUS_INCLUDE_PATH="~/git/hep_evd/:$CPLUS_INCLUDE_PATH
```

This either needs running every time or putting in your `.bash_profile` or similar.

Since LArSoft is much more modular, there is also a small chance you'll be missing some linked libraries...If you are interecting with common reconstructed objects (`recob::Hit` / `recob::PFParticle`) and have the general helpers (`FindManyP`) etc, you should be fine, but otherwise you may also need to update your `CMakeLists.txt`

## Custom Visualisation

In LArSoft, you need to include HepEVD manually, to visualise custom things, add scores to hits, etcetc.

First, we need to include HepEVD in whatever LArSoft module or modules you are interested in visualising.
It is recommended to include the LArSoft helpers too,
but it isn't technically required, just means you will need to manage the server state and build all the HepEVD objects yourself.

You can look at the `examples/basic.cpp` for something that does that, but it is more difficult to use the server across functions / files like that.

```
#define HEP_EVD_LARSOFT_HELPERS 1
#include "hep_evd.h"
```

Now the LArSoft helpers and core HepEVD code can be used inside algorithms. As stated in the last point, managing your own server instance and state is a bit of a pain (you'd need to pass it around, or make it global and what not), whereas the helpers deal with all that for you. To use the helpers, there is 3 main steps, outlined below:

```cpp
// First, and most importantly, a Geometry needs registering.
// Without a geometry, no other commands will run.
// It is safe to call this multiple times, but the geometry wont update after the first call.
HepEVD::setHepEVDGeometry();

// Next, we want to register something to actually render.
// evt here is just the art::Event const& object you should have access to.
// And the module label is the std::string that points to the module you wish to grab hits from.
// This is probably gaushit or hitfd or similar.
HepEVD::addRecoHits(evt, m_hitModuleLabel);

// Or render out PFOs..
// Similarly needs the art::Event and a module label.
// That is probably pandora or some derivative.
HepEVD::addPFOs(evt, m_pfpModuleLabel);

// You can look at examples/basic.cpp for ideas on rendering custom markers (points, lines, rings).
// This would let you more easily add say candidate vertices to a plot.

// There is also some basic capabilities for assigning arbitrary scores to hits/particles, which
// can then be coloured in the EVD.
// This is achieved by requesting a map from either recob::Hit or recob::SpacePoint to HepEVD::Hit.
HepEVD::RecoHitMap* recoHitToEvdHitMap = HepEVD::getHitMap();
HepEVD::SpacePointHitMap* spacePointToEvdHitMap = HepEVD::getSpacePointMap();

// Once you have the map, you can then simply assign values to the hits by passing over a dictionary
// of type std::pair<std::string, double>.
for (const auto &hit : hitVector)
{
    const double scoreForHit = scores[hit];

    recoHitToEvdHitMap->at(hit)->addProperties({
        {"VertexScore", scoreForHit},
        {"PDG", someMCLookupMap[hit]},
    });
}

// Finally...when you want to run the actual EVD, start the server.
HepEVD::startServer();

// Instead of always starting the server, you can also save the current
// state and choose which state to show in the WebUI.
// To achieve this, instead of calling startServer, instead save the state.
// This will save the current state and start a new one.
HepEVD::saveState("Vertexing");

// Saving the state can optionally be given a minimum size as well, such that
// the event display will start up automatically, once at least N states are reached.
HepEVD::saveState("Vertexing", 5);
```

These 3 steps will include HepEVD in your build, add some objects to it, and start it. From there, normal SSH port forwarding instructions
can be used to access the event display, if it's running on a remote machine. If it's on a local machine, or port forwarding is setup, you can then just visit the URL it says in a browser.

The code in [`larsoft_helpers.h`](https://github.com/CrossR/hep_evd/blob/main/include/larsoft_helpers.h) should give you an idea of what capabilities are easily available, including how to set cluster level properties, MC hits and a bit more.