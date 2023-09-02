# Pandora + HepEVD Helpers

HepEVD is mostly written to be project-agnostic, so it should work anywhere that the required information can be passed over.
However, there are some basic helpers to populate HepEVD with event data, and manage the server state using Pandora objects.

There is 3 main steps:

- Update the `CPLUS_INCLUDE_PATH`, so your build tool can find HepEVD. Since the project is header-only, no changes are needed in the actual build files.

```
export CPLUS_INCLUDE_PATH="~/git/hep_evd/:$CPLUS_INCLUDE_PATH
```

- Include HepEVD in whatever Pandora file or files you are interested in visualising. It is recommended to include the Pandora helpers too,
but it isn't technically required, just means you will need to manage the server state and build all the HepEVD objects yourself. You can look at the `examples/basic.cpp` for something that does that, but it is more difficult to use the server across functions / files like that.

```
#define HEP_EVD_PANDORA_HELPERS 1
#include "hep_evd.h"
```

- Now the Pandora helpers and core HepEVD code can be used inside algorithms. As stated in the last point, managing your own server instance and state is a bit of a pain (you'd need to pass it around, or make it global and what not), whereas the helpers deal with all that for you. To use the helpers, there is 3 main steps, outlined below:

```
# First, and most importantly, a Geometry needs registering.
# Without a geometry, no other commands will run.
# It is safe to call this multiple times, but the geometry won't update after the first call.
HepEVD::setHepEVDGeometry(this->GetPandora().GetGeometry());

# Next, we want to register something to actually render.
# We could render 2D hits by passing in a CaloHitList
HepEVD::add2DHits(pCaloHitList);

# Or render out PFOs by passing a PFOList
HepEVD::addPFOs(this->GetPandora(), pPfoList);

# Further helpers for 3D hits, clusters etc could be added fairly easily, but don't exist right now.
# You can also look at examples/basic.cpp for ideas on rendering custom markers (points, lines, rings)
# There is also some basic capabilities for assigning arbitrary scores to hits/particles, which
# can then be coloured in the EVD.

# Finally...when you want to run the actual EVD, start the server.
HepEVD::startServer();

These 3 steps will include HepEVD in your build, add some objects to it, and start it. From there, normal SSH port forwarding instructions
can be used to access the event display, if its running on a remote machine. If its on a local machine, or port forwarding is setup, you can then just visit the URL it says in a browser. 