# Contributing to DOTS

This document says how changes to this repository are made. Who decides
what goes into the specification is in [GOVERNANCE.md](GOVERNANCE.md).

## 1. Kinds of change

- **Normative**: changes the ABNF blocks, the requirements or the
  definitions of the specification. A normative change that changes the
  format, that is, what a stream is, raises `major` or `minor` in both
  `binary.md` and `content.md` of its flavour
  ([dots](dots/), [dots annotated](dtan/)). Any other normative change,
  such as one to the requirements on readers or writers, raises
  `update` in the documents it touches. Section 1 of `binary.md` states
  the rule.
- **Editorial**: changes the wording of the specification without
  changing its meaning. It raises `update` in the document it touches.
- **Other**: the README, the logo, the examples and validation suite
  indexes, the layout of the repository. It changes no version.

## 2. Proposing a normative change

1. Open an issue that states the problem and the proposed change: the
   sections and requirement IDs it touches, any flag bit or version it
   needs, and whether existing streams stay valid.
2. Make the change on a branch, one change per branch, for example
   `feat/<short-name>`.
3. In the same branch, raise the version as Section 1 says and add or
   update the examples and the validation suite streams of the flavour
   that the change affects.
4. Open a pull request that refers to the issue (`Closes #N`).
5. The maintainer accepts or declines it and gives the reason on the
   pull request. An accepted pull request is squash-merged into `main`.

Editorial and other changes may be proposed as a pull request without an
issue. The maintainer may commit them directly to `main`.

## 3. Examples and validation suite

The examples and the streams of the validation suite are few and small:
the examples show complete streams, and each stream of the suite
illustrates a specific point of the specification. They are versioned
with it: each states the version it conforms to, and a change that
alters its meaning updates it in the same pull request.

## 4. Commit messages

Commit messages follow
[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).
The types used here are:

| Type    | Use                                                                       | Version                                            |
|---------|---------------------------------------------------------------------------|----------------------------------------------------|
| `feat`  | Normative addition                                                        | `minor`, or `update` if the format does not change |
| `fix`   | Normative correction                                                      | `minor`, or `update` if the format does not change |
| `docs`  | Editorial change to the specification, or a change to other documentation | `update`, or none                                  |
| `chore` | Layout, tooling, housekeeping                                             | none                                               |

A change that makes existing streams invalid, or changes their meaning,
is marked with `!` after the type, or a `BREAKING CHANGE:` footer, and
raises `major`. While `major` is 0, it raises `minor` instead: before
1.0.0, a `minor` may be incompatible with the one before it.

The optional scope names the document: `binary` or `content`. On its
own it means that document of both flavours; for one flavour, the scope
starts with its folder: `dots/binary` or `dtan/content`. For example:

```
feat(binary): add a flag for looping streams
feat(binary)!: widen dimensions to two octets per axis
fix(dots/binary): correct the ABNF of a run
docs(dtan/content): clarify the example in Section 4
chore: move examples into examples/
```

The subject is in the imperative mood, in lowercase, without a final
full stop.

## 5. Licence of contributions

Section 4 of [GOVERNANCE.md](GOVERNANCE.md) applies: by submitting a
contribution you confirm that you wrote it or have the right to submit
it, and you license it under CC BY 4.0.
