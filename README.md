# DOTS
Dots On Tiny Surfaces

DOTS is a small format for animated pictures: a grid of cells, eight
dots in each, switching on and off from one frame to the next.

It comes in two flavours:

- **dots** (`.dots`): the dots alone.
- **dots annotated** (`.dtan`): the dots with annotations on top, as
  text (UTF-8).

## The idea

The aim is to help people connect through machines as different as a
terminal, a tiny display and a Braille tablet. A DOTS cell, eight dots
in two columns of four, is exactly the shape of an eight-dot Braille
cell, so the same picture can be lit pixels on one screen and raised
dots on another.

It might be used for:

- Animations in a terminal, drawn with Braille characters.
- Games with maps and labels.
- Pixel art and ASCII art.
- Shared notes and boards that many people can look at.
- Status panels that can say what they mean.
- Code adorned by illustrations.

## Minimal

DOTS is designed to use a minuscule fraction of your machine resources.
But being light is not the main point. The main point is the look: a
grid of dots, a style of its own.

## Where to look

Each flavour has its own specification in two parts: `binary.md`
covers the layout of a stream, and `content.md` covers what it carries
and how it is composed.

| Flavour        | Specification                                        | Streams                                                                                  |
|----------------|------------------------------------------------------|------------------------------------------------------------------------------------------|
| dots           | [binary](dots/binary.md), [content](dots/content.md) | [examples](dots/examples/README.md), [validation suite](dots/validation-suite/README.md) |
| dots annotated | [binary](dtan/binary.md), [content](dtan/content.md) | [examples](dtan/examples/README.md), [validation suite](dtan/validation-suite/README.md) |

Logo can be found [here](logo/README.md).

## License and governance

The documents are licensed under CC BY 4.0, see [LICENSE](LICENSE).
[GOVERNANCE.md](GOVERNANCE.md) says how DOTS is developed and what may
be called DOTS.

<a href="logo/README.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./logo/dots-logo-dark.svg">
  <img alt="Logo" src="./logo/dots-logo-light.svg">
</picture>
</a>
