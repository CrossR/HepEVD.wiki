# Public Data

To view data on the [public website](https://crossr.github.io/HepEVD/), you need first to have everything you want to see running
in HepEVD. Follow the other instructions for that, and come back here once you have it running with the state or states you
wish to show publicly.

## Exporting the Data

There is an included script in `tools/publish_gist.py` that will walk you through the publishing process.
Use the `--help` text to change any default arguments (if for example the HepEVD server isn't running locally, or not
on port 5555 etc).

Essentially, once that script runs it creates a new folder with 2 sorts of files:

 - **Numbered state files**: For example `0_Input_2D_Hits.json` which contains all the state data for that state. This includes
   the name, hits, MC Hits, MC Truth string, particles and any markers.
 - **Top Level File**: There is also a top level `eventDisplayInfo.json` file, that brings together all of these other files.
   This means that it contains the event level info, such at the geometry and config, and then links to the other files.

Check your `eventDisplayInfo.json` file and remove any states you don't care about, as well as deleting the corresponding
state file, and updating `numberOfStates` accordingly.

Once this is done, you can move to following the instructions about uploading to GitHub gists.

## Storing the Files

The easiest way to store these files is in a [GitHub Gist](https://gist.github.com).
You can make either a public or secret gist for this either work.

A secret gist just means you can only view it with the full URL, whereas public ones are
listed on your profile.

Make a new gist, and give it a sensible name. Then you can follow the scripts instructions:

 - If you have small state files, you might just be told to drag and drop all the files over into the gist.
 - If you have large files, you may instead be directed to only upload the `eventDisplayInfo.json` metadata file.
 - In both cases, just make sure the file names are all valid. Sometimes if you only upload one file, it won't be given a name.

If you have small files, drag them, make the gist and copy its full URL back into the terminal.
This will then show you the full URL to view your event display on the public website.

If you have large files, after uploading the `eventDisplayInfo.json` file, you'll be directed instead
to perform a few git actions:

 - Clone the gist down (Gists are just git repos in the background)
 - Copy over, commit and push the larger state files (since the WebUI doesn't like files over ~2MB, but the git interface is fine).

With that done, both large and small states can open the given URL to view their data.
 
You can also add a citation to this file, if useful:

```json
    "citation": {
        "text": "Powered By MicroBooNE Open Data",
        "url": "https://microboone.fnal.gov/documents-publications/public-datasets/"
    }
```

## Viewing the data

Finally, once you have your files all uploaded, you can view them by going to the public event display
at https://crossr.github.io/HepEVD.

You should just be able to follow the printed URL from the script, but if you lost that or need to
view an older gist file, you can view it as follows.

Grab the URL of your gist from the URL base, which looks something like:

```
https://gist.github.com/CrossR/XXXYYYZZZ
```

The URL is passed as follows:

```
https://crossr.github.io/HepEVD/?gist=CrossR/XXXYYYZZZ
```

i.e. the full regular URL, then `/?gist=$USER/$GIST_ID`.

Loading the page should then load your data as normal.

Please note that some parts aren't currently included in the public version, such as showing images.
This is mostly due to the bloated size of the states when using images.