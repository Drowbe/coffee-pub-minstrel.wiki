# Coffee Pub Minstrel

**Audience:** everyone -- GMs running a game with Minstrel, and contributors changing it.

The live-session audio console for Foundry VTT: start and stop music without hunting through the
playlist sidebar, build reusable ambient environments, fire dramatic cues, and let combat and scene
changes drive the soundtrack on their own. Minstrel is part of the Coffee Pub suite and requires
Coffee Pub Blacksmith.

![The Minstrel window on the Dashboard tab: now-playing readouts for music, environment and interface across the top, and racks of sound scenes, playlists and cues below](https://raw.githubusercontent.com/Drowbe/coffee-pub-minstrel/master/documentation/assets/product-overview.webp)

This page routes. Each section points at the document that answers the question rather than answering
it here.

## Using Minstrel at the table

[Getting started](userguide-getting-started) covers what Minstrel does, what it needs
installed, and what changes on screen the moment it is enabled. Then one guide per tab:
[the Dashboard](userguide-dashboard) for running a session,
[sound scenes](userguide-soundscenes) for building reusable audio programs,
[cues](userguide-cues) for sounds you fire by hand,
[playlists](userguide-playlists) for your library, and
[automation](userguide-automation) for rules that change the soundtrack for you, and
[the menubar](userguide-menubar) for running a session without the window open.

## Working on Minstrel itself

[The architecture map](architecture-minstrel) is the entry point: how the managers
relate, the startup order and why it is that order, and the two facts that explain most of the
codebase. Each subsystem then has its own architecture document, listed in the sidebar --
[sound scenes](architecture-soundscenes),
[playback](architecture-playlists),
[automation](architecture-automation),
[cues](architecture-cues),
[the dashboard](architecture-dashboard),
[storage](architecture-storage), and
[the window and render pipeline](architecture-window).

Minstrel exposes no API to other modules; it is a leaf consumer of Blacksmith rather than a provider.
For the surfaces it builds on, see the
[Blacksmith wiki](https://github.com/Drowbe/coffee-pub-blacksmith/wiki).

## Known issues

Defects that are real and unfixed are in [known issues](known-issues).
