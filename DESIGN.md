# Slough House design notes

## Identity

An old personnel file and a rubber stamp. Slough House brings the worn London world of Slow Horses to the desktop: tobacco, paper, damp streets and a little office light. It should feel tired, practical and watchful, like a 1970s spy paperback. Red is a small stamp, never a large painted surface.

## Materials and roles

| Material | Color | Role |
| --- | --- | --- |
| Tobacco | `#1a1907` | Main ground |
| Ashtray | `#141306` | Opaque bar, menus, popups and lock |
| Closed file | `#2b290d` | Raised surfaces and selected menu rows |
| Old file | `#4a4512` | Text selection |
| Paper | `#efdcb0` | Main text |
| Carbon copy | `#948c5c` | Comments and quiet text |
| Nicotine | `#b5a73c` | Hover, controls and added lines |
| Stamp | `#e0553a` | Focus, selected borders, keywords and deleted lines |
| Desk lamp | `#dc8a4e` | Numbers |
| Manila | `#d9bd6a` | Strings and graph middles |
| Rain | `#8fb0a4` | Functions |
| Umbrella | `#68a098` | Types, changed lines and graph lows |
| Corduroy | `#c98568` | Secondary syntax |
| Desk wood | `#8f5a34` | Terminal brown |

## Terminal colors

The terminal keeps the same fixed ink set. Red is stamp ink, green is nicotine, yellow is manila, blue is umbrella teal, magenta is corduroy and cyan is rain. Brighter slots lift those materials for readable signals. Brown stays a supporting ink. Keywords and deleted lines use the stamp; errors use the lighter red #f07355. Labels and symbols must also distinguish errors and changes.

## Surfaces

The bar is opaque ashtray with paper text and #ecd58c for the active item. Popups, menus, launcher, notifications and lock use the same opaque ashtray ground. Their thin #857d4c borders sit at 0.55 opacity. Menu and launcher selection stays closed-file dark with #fbefd0 text and a complete two-pixel stamp border. Hover uses nicotine; focus uses stamp. The active window border uses #d2452c.

Text selection uses old file with bright paper. Buttons keep readable text through hover and press: light labels on dark surfaces, dark labels on nicotine and error fills. Graphs rise from umbrella through manila to stamp. There are no translucent panels or decorative glows.

## Wallpapers

Real promo stills and London photographs, printed with one fixed ink set in Chromoth. Eleven still views: 01 desk, 02 files, 03 stairs, 04 alley, 05 umbrellas, 06 door, 07 bus, 08 station, 09 tunnel, 10 signal and 11 barbican. Their worn paperback print supplies the texture; the interface stays plain. Three walls move in backgrounds/loops/: slow rain on 05 umbrellas, fine rain trails on the windows, one ink dot wide, and a breathing lamp on 07 bus, snow and a breathing signal on 10 signal. The print itself drifts too: Chromoth prints each picture several times with slightly shifted dots, and every dot moves to the next print at its own moment, about once every three seconds. Lamps work the same way, between a dim and a bright print. Near-black areas stay still and the print never flickers. No intros.

## Avoid

- Bright selected rows, large red panels and red decoration.
- Neon spy gadgets, glossy glass, glowing edges and gradients in the interface.
- New colors outside the fixed ink set.
- Motion that moves the whole picture, animated faces and start-up sequences.
