# Furniture Assembly

A browser game where you assemble flat-pack furniture by following the manual, in isometric view.

**Play online:** https://infoaxy88-cmyk.github.io/Furniture_Assembly/

## How to play

- The manual shows the piece to use: code, shape and quantity.
- Drag the piece from the box onto the furniture (on touch screens: tap the piece, then the spot).
- Phillips screws go in the brown holes: tap them to tighten.
- Every correct piece is worth 100 points, mistakes take some away. A streak without mistakes and your time count too.
- Some pieces will be left over at the end. That is normal.

## Levels

One level unlocks at a time: the next one opens when you complete the current one. Progress and records are saved in the browser.

1. Stool Pino
2. Bookcase Pico
3. Table Brio
4. Nightstand Nox
5. Shelving Kube
6. Desk Skrif
7. Bed Sömn
8. Dresser Låda
9. Bunk bed Kojan
10. Wardrobe Stor

In levels 6 and 8 the drawers are hollow and have to be assembled: at the drawer step a sub-assembly window opens (bottom, back, two sides, front, Phillips screws) that you complete before moving on.

At the start of every level the pieces in the box are shuffled with an animation and their letters change at random: the manual always uses the letters shown in the box at that moment, so you have to recognize the piece by its picture and name as well as its code.

When there is a back panel (bookcase, nightstand, shelving, desk, dresser, wardrobe) assembly has three extra steps: turn the furniture face down, put a nail in each of the 4 corners of the panel (one tap each), and stand the furniture back up.

## Install as an app

The game is a PWA: opened from an https address (for example GitHub Pages) it can be installed and then works without a network connection.

- Android / Chrome: an "Install" button appears at the top, or use menu ⋮ → Install app.
- iPhone / Safari: Share → Add to Home Screen.

## Music

The smooth jazz soundtrack (electric piano, walking bass, brushes and a melody that improvises over the harmony) is composed and synthesized by the game itself with Web Audio: there are no audio files, so there are no rights to manage, and it works offline. It starts on the first tap and is muted with the ♪ button at the top; your choice is remembered.

## Finnish mode

Completing the last level unlocks Finnish mode, with a Finnish flag at the top. When you turn it on, the music switches from smooth jazz to Ievan polkka (a traditional Finnish tune, arranged and synthesized by the game) and a speech-bubble button "?@#!" appears that says "Perkele!" when pressed. The shout is the recording in `audio/perkele.mp3`; if the browser cannot play it, the game falls back to a synthesized voice.

With Finnish mode on, a red stress bar appears at the top and fills in 30 seconds while you play. Nothing happens during the first two thirds; in the last third the view of the furniture gets blurrier and blurrier and the text `if stressed press "?@#!"` appears. Pressing the speech bubble resets the bar and the view comes back into focus.

## Development

It is a single static page, `index.html`, with no dependencies and no build step. To try it locally just open it in a browser.
The fonts (Bricolage Grotesque and Inter, OFL license) are included in the `fonts/` folder: the game also works offline.
