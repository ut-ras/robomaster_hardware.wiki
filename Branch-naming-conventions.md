To know what we're looking at when we check out a branch, we have the following naming patterns for branches in this repository:

### `main`
`main` is the main branch of the repository. This branch is protected (meaning not everyone can change it willy-nilly) and is reserved for revisions that we _know_ are functional.  
To contribute, create a `feature/*` branch, make your changes, and create a [pull request](/ut-ras/robomaster_hardware/pulls)!

### `feature/*`
`feature/*` represents any \*new\* stuff we're working on. So, if you're making something new, create a new branch starting with `feature/` and go to town.

### `board/*`
`board/*` is reserved for branches that are mainly working on a single board. Typically, feature branches are merged into this one, and these are, upon completion, merged into `main`.

### (more to come)