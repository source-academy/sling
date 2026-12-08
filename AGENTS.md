# Instructions for AI agents

## Commands

The repository has no continuous integration, so run the checks yourself.

* The Linux daemon (`linux`, C11, Linux only: it uses `epoll`) needs the submodules (`git submodule update --init`, which fetches Sinter and Mosquitto). Build it with `mkdir build && cd build && cmake ../linux && make`. It compiles with `-Wall -Wextra -pedantic -Werror`, so a warning is a failure.
* The JavaScript client (`client-js`) uses Yarn: `yarn eslint`, `yarn build` (tsc) and `yarn format` (ESLint fix, then Prettier).
* The protocol is in `Sling.md`. The daemon and the client both implement it: `common/sling_message.h` (the packed structs of the messages) and `client-js/src/slingProtocol.ts` with `serialiser.ts` must describe the same bytes, so change them together.
* Message ids are shared by every message type that a device sends (hello, status, display, monitor). A client processes them in order and relies on that.

## Comments

* Write no comment by default. Add one only to say why: a constraint, a non-obvious decision, a workaround, an invariant, or a trap.
* Never say what the code already says. Never tell history: no issue or pull request numbers (a TODO is the exception, below), review findings, "used to" or "previously". That belongs in the commit message and the pull request.
* No commented-out code. Delete it; git remembers.
* A TODO links an issue: `TODO(#123): ...`. This is the one place for an issue number in a comment, because the link is what keeps the TODO from rotting.
* When you change or delete code, fix or delete the comments about it.
* Leave alone when cleaning up comments: `deps` (the submodules).
* To clean up existing comments, follow the guide <https://docs.sourceacademy.org/developer/comment-cleanup> (source: `app/developer/comment-cleanup.md` in the `docs` repository).
