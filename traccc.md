# traccc/detray + HepEVD Helpers

## traccc Specific Concerns

The `traccc` helper file is fairly new, so doesn't have everything added in yet, so the results should be taken with a small grain of salt.
Missing bits:

 - I don't write out every detector surface at the moment. The ones I've seen that need implementing are `concetric_cylinder2D` and `ring2D`, but I've not looked at how to best get the required information for doing that out yet.
 - Need to hook up adding custom properties to the spacepoints. This would allow you to colour the points based on scores / criteria etc, to more easily visualise seeds or groups hits etc.

## Custom Visualisation

In traccc, you need to include HepEVD manually, to visualise custom things, add spacepoints / seeds / tracks, etcetc.

First, we need to include HepEVD in whatever traccc file or files you are interested in visualising.
It is recommended to include the traccc helpers too,
but it isn't technically required, just means you will need to manage the server state and build all the HepEVD objects yourself.

You can look at the `examples/basic.cpp` for something that does that, but it is more difficult to use the server across functions / files like that.

```
#define HEP_EVD_TRACCC_HELPERS 1
#include "hep_evd.h"
```

Now the traccc helpers and core HepEVD code can be used inside algorithms. As stated in the last point, managing your own server instance and state is a bit of a pain (you'd need to pass it around, or make it global and what not), whereas the helpers deal with all that for you. To use the helpers, there is 3 main steps, outlined below:

```cpp
// First, and most importantly, a Geometry needs registering.
// Without a geometry, no other commands will run.
// It is safe to call this multiple times, but the geometry wont update after the first call.
// This is currently only setup to work with a detray detector configuration.
auto det = detray::io::read_detector<host_detector_type>(host_mr, cfg);
host_detector = std::move(det.first);
HepEVD::setHepEVDGeometry(host_detector);

// Next, we want to register something to actually render.
// That could just be some spacepoints...
HepEVD::addSpacepoints(vecmem::get_data(spacepoints_per_event));

// Or seeds...
// (Which we need the spacepoints for as well)
HepEVD::addSeeds(vecmem::get_data(seeds), vecmem::get_data(spacepoints_per_event));

// Or track canidates...
HepEVD::addTrackCandidates(traccc::get_data(track_candidates), host_detector);

// Or final track states...
HepEVD::addTracks(traccc::get_data(track_states), host_detector);

// You probably don't want to render everything at once though!
// Rendering the track candidates / states will render both the lines and the individual measurements
// that were used. See below for looking at multiple things.

// You can look at examples/basic.cpp for ideas on rendering custom markers (points, lines, rings).
// This would let you more easily custom markers to the EVD.

// Finally...when you want to run the actual EVD, start the server.
HepEVD::startServer();

// Instead of always starting the server, you can also save the current
// state and choose which state to show in the WebUI.
// To achieve this, instead of calling startServer, instead save the state.
// This will save the current state and start a new one.
// This would allow you to say show the CPU and CUDA output in one visualisation,
// or view the differences between the track candidates and the final tracks,
// just by swapping the EVD state in the GUI.
// Saving the states is achieved by simply calling save between every output.
HepEVD::addSpacepoints(vecmem::get_data(spacepoints_per_event));
HepEVD::saveState("Spacepoints (CPU)");

HepEVD::addSpacepoints(vecmem::get_data(spacepoints_cuda_buffer));
HepEVD::saveState("Spacepoints (CUDA)");

HepEVD::addSeeds(vecmem::get_data(seeds), vecmem::get_data(spacepoints_per_event));
HepEVD::saveState("Seeds (CPU)");

HepEVD::addSeeds(vecmem::get_data(seeds_cuda_buffer), vecmem::get_data(spacepoints_cuda_buffer));
HepEVD::saveState("Seeds (CUDA)");

// Now we can start the server, and we should have 4 filled in user swappable states,
// at the top of the UI, to pick between.
HepEVD::startServer();

// Saving the state can optionally be given a minimum size as well, such that
// the event display will start up automatically, once at least N states are reached.
HepEVD::saveState("Seeding", 5);
```

These 3 steps will include HepEVD in your build, add some objects to it, and start it. From there, normal SSH port forwarding instructions
can be used to access the event display, if it's running on a remote machine. If it's on a local machine, or port forwarding is setup, you can then just visit the URL it says in a browser.

The code in [`traccc_helpers.h`](https://github.com/CrossR/hep_evd/blob/main/include/traccc_helpers.h) should give you an idea of what capabilities are easily available, and how the traccc / detray objects are converted for use in the EVD.