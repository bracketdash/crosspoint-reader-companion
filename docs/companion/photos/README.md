# Device photos

Real photos of the companion running on hardware, used by the top-level README.

| File | Shot | Status |
| --- | --- | --- |
| `home-lyra-column.jpg` | Lyra Extended home screen with Sophocles beside the menu | ✅ |
| `home-classic-cover.jpg` | Classic home screen with Vellum beside the book cover | ✅ |
| `neglected.jpg` | A Peckish or Neglected companion | ⬜ still wanted |
| `settings-picker.jpg` | The character picker in Settings | ⬜ still wanted |

The two missing shots have marked places in the top-level README: look for the comments that say
"would sit well here", and replace the comment with the photo.

Earning a Neglected shot takes three days of not reading, so that one needs patience or a
temporarily lowered threshold in `lib/Companion/CompanionMood.h`.

## Before committing a photo

These are published on a public repository, so:

- **Strip the metadata.** Phone photos embed GPS coordinates. Saving through Pillow without
  passing `exif=` drops everything; the two files here were processed that way and carry no
  metadata at all.
- **Crop to the device** and resize to around 900px wide. The existing files are 80–95 KB each;
  a raw phone photo is 1–5 MB and has no business in a firmware repository.

## Taking them

Landscape or portrait both work — portrait suits the X3's shape. Straight-on beats angled, and
a lamp *behind* you rather than overhead avoids the sheen e-ink picks up.
