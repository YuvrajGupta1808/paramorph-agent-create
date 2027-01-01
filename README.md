# paramorph-agent-create

An AI agent that will turn a text description into a 3D part. It is part of [Paramorph Studio](https://github.com/YuvrajGupta1808/paramorph-studio), an open-source CAD app (a program for designing parts) for single 3D parts, and a personal project by Yuvraj Gupta.

## Why it is a separate repo

It has one job: text in, new part out. Turning an existing file into editable steps is a different job with its own repo, [agent-rebuild](https://github.com/YuvrajGupta1808/paramorph-agent-rebuild). Code that both agents need goes into [core](https://github.com/YuvrajGupta1808/paramorph-core).

## Status

### Works today

No code yet. Apart from this README, the repo holds only shared setup files, such as the CI workflows (automatic checks on GitHub), the coding rules in `CLAUDE.md` and the template for plans.

The app already has code for building a part from a description, but it has not been tried by hand in Paramorph yet. It is part of the AI assistant that came with Chili3D, the app that Paramorph builds on ([AI-1](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#ai-features)).

### Planned

An agent that reads a description, such as the size of a box and its rounded edges, and makes the part. Building parts from text is not the main feature of Paramorph [for now](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#out-of-scope-for-now). Changing an existing part comes first.

## Run and test

There is nothing to run or test yet. The first code brings its build and test commands in the same pull request. Until then, CI checks only [the pull request itself](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/standards/README.md#the-pipeline).

## How it fits with the other repos

None of these connections exists yet. This is the plan:

- [app](https://github.com/YuvrajGupta1808/paramorph-app): where people see and edit the part.
- [core](https://github.com/YuvrajGupta1808/paramorph-core): the connection to the app, the AI client and the retry loop.

The full list of repos is in [paramorph-studio](https://github.com/YuvrajGupta1808/paramorph-studio/tree/develop#repositories).

## License

MIT, as [chosen for every Paramorph repo except `app`](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#limits-to-work-within). The text is in [paramorph-studio's LICENSE](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/LICENSE).
