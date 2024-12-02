## Helpers

HepEVD is mostly written to be project-agnostic, so it should work anywhere that the required information can be passed over.
However, there are some basic helpers to populate HepEVD with event data, and manage the server state using Pandora /  LArSoft 
/ traccc objects.

## Installation + Usage - C++

The installation for C++ is the same for all builds:

First, setup the codebase.

Follow the basic installation instructions: `git clone` the repo, then `cd` inside and run the setup script with `./get_extern_deps.sh`.

Update the `CPLUS_INCLUDE_PATH`, so your build tool can find HepEVD. Since the project is header-only, no changes are needed in the actual build files (_Not always true for LArSoft, check the LArSoft Helpers page_).

```
export CPLUS_INCLUDE_PATH="${HOME}/git/HepEVD/:$CPLUS_INCLUDE_PATH"
```

This either needs running every time or putting in your `.bash_profile` or similar.

Then, check the specific helper you are interested in for how to actually start using the EVD in your code.

[Pandora Helper Setup](https://github.com/CrossR/HepEVD/wiki/Pandora)

[LArSoft Helper Setup](https://github.com/CrossR/HepEVD/wiki/LArSoft)

[traccc / detray Helper Setup](https://github.com/CrossR/HepEVD/wiki/traccc)

A specific helper isn't needed, but it does make management of the state much easier.
The [`basic.cpp` example](https://github.com/CrossR/HepEVD/blob/main/example/basic.cpp) gives an idea of more "raw"
usage of the server, without a helper.

## Installation + Usage - Python

First, follow the instructions in the `python_bindings/README.md` file, to install the `HepEVD` python package.

You can then follow the documentation linked below to use those bindings:

[Python Bindings](https://github.com/CrossR/HepEVD/wiki/Python-Bindings)

## Making Data Publicly Available

Since there is a demo site available at https://crossr.github.io/HepEVD/, if you host the HepEVD state files somewhere
publicly accessible, you are able to view them via the demo site without any installation at all.

This can be useful for showing data to other people for outreach or more.

[Export Data Instructions](https://github.com/CrossR/HepEVD/wiki/Upload-Data-for-Viewing-Via-GitHub-Pages)