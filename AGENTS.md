# AGENTS.md

This is a MirrorDash module: a panel on the mirror, built with `mirrordash-sdk`.

Rules for AI agents: run `uvx mirrordash-sdk guide` and read it before changing anything. It is always the version of the rules that matches the SDK the module was made with.

Commands:

```bash
uv run pytest                          # the module's tests
uvx mirrordash-sdk validate            # check the module's structure
uvx mirrordash-sdk dev-setup -e        # set up a local mirror with this module on it
uvx mirrordash-sdk start               # start it: http://localhost:8000/ (admin password: mirrordash)
uvx mirrordash-sdk release X.Y.Z       # tag and publish a new version
```
