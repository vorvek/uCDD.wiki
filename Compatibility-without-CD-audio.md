# Compatibility without CD audio

This page lists DOS games that have no Red Book CD audio and that run from a disc image on the μCDD drive. For the games with CD audio, see [Compatibility](Compatibility). The tests use 86Box (Pentium II, Sound Blaster 16) with JEMMEX.

Columns:

- **Tested to**: the last part of the game that the tests reached.
- **Since**: the first μCDD version where the game was tested and works.

## Working games (1)

| Game | Tested to | Since | Notes |
|---|---|---|---|
| BioForge | Intro | 0.9.5-a1 | Install with `UCDD -install -vcpi`. |

**`-vcpi` games:** BioForge uses the Phar Lap 286 extender. The game writes directly into the descriptor tables of the protected-mode host. The μCDD DPMI host does not permit this, and the game stops with `DESCRIPT.C, 244`. With `UCDD -install -vcpi`, the extender uses VCPI and the game sends its sound directly to the card. Set the game's sound settings to the physical card.
