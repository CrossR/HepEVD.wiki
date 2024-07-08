## Helpers

HepEVD is mostly written to be project-agnostic, so it should work anywhere that the required information can be passed over.
However, there are some basic helpers to populate HepEVD with event data, and manage the server state using Pandora /  LArSoft 
/ traccc objects.

## Installation

The installation is the same for all builds:

First, setup the codebase.

Follow the basic installation instructions: `git clone` the repo, then `cd` inside and run the setup script with `./get_extern_deps.sh`.

Update the `CPLUS_INCLUDE_PATH`, so your build tool can find HepEVD. Since the project is header-only, no changes are needed in the actual build files (_Not always true for LArSoft, check the LArSoft Helpers page_).

```
export CPLUS_INCLUDE_PATH="${HOME}/git/HepEVD/:$CPLUS_INCLUDE_PATH"
```

This either needs running every time or putting in your `.bash_profile` or similar.

Then, check the specific helper you are interested in for how to actually start using the EVD in your code:

[Pandora Helper Setup](https://github.com/CrossR/HepEVD/wiki/Pandora)

[LArSoft Helper Setup](https://github.com/CrossR/HepEVD/wiki/LArSoft)

[traccc / detray Helper Setup](https://github.com/CrossR/HepEVD/wiki/traccc)

And basic instructions for making data publicly available:

[Export Data Instructions](https://github.com/CrossR/HepEVD/wiki/Upload-Data-for-Viewing-Via-GitHub-Pages)