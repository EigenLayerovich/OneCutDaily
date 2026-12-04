## Inspiration

Every kid has argued over who gets the bigger half of a cookie. Splitting something fairly by eye feels easy, but it is surprisingly hard to get right. We wanted a daily game you understand in two seconds, that nobody gets perfect every day, and where the best part comes after you play: you see how everyone else did.

## What it does

**One Cut** posts one paper shape on Reddit every day. You get **one straight line, no do-overs**.

1. **Drag** a line across the shape and nudge either end.
2. **Cut.** The pieces slide apart and the server measures them to 0.1%. Your score is just how far off you were (*off by 0.4*).
3. **Compare.** Every other Redditor's cut is drawn over the shape as faint string art, with an error histogram, "sharper than 87% of 1,204 cutters", and a daily top-cuts board.

The week has a rhythm, from an easy Monday to a strange weekend:

| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|
| smooth pebble, ½ | lumpy, ½ | lobed, cut off ⅓ | shape with a hole, ½ | two islands, ½ | wild, cut off ⅓ | Sunday Special, ½ |

It is built for Reddit, not just hosted on it:

- **Daily posts are automatic.** A scheduler creates the post at midnight UTC with a pinned discussion comment.
- **Comment my result** posts a spoiler-free result card as you.
- **Streaks and rank flair.** After a few days you earn a rank (Butter Knife → Bread Knife → Chef's Knife → Scalpel → Laser) you can wear as subreddit flair.
- **Player-made shapes.** Draw a loop with your finger, name it, pick a goal, and it becomes a new playable post.
- **Replayable.** Endless practice mode after the daily cut, and old posts stay playable as an archive.
- **Works logged out.** You can cut and see the crowd without an account. We only ask you to log in when you'd want to save a streak.
- **Accessible.** Keyboard play (arrows move the line, `[` `]` rotate it, Enter cuts), screen-reader labels, reduced motion, and a mute button.

## How we built it

- **Devvit Web** with a **React 19 + Vite** client and a **Hono** server, using **Redis** for all state.
- **Three entry points:**
  - a tiny inline feed card that renders instantly from post data;
  - the full game;
  - the shape maker.
- **Shapes come from the date.** A seeded superformula plus harmonics gives every player the same shape, so there are no content files to maintain.
- **Exact scoring.** Each ring is clipped against the cut's half-plane (single-plane Sutherland–Hodgman) and the area is measured with the shoelace formula:

$$A = \frac{1}{2}\sum_{i} \left(x_i\,y_{i+1} - x_{i+1}\,y_i\right)$$

Holes are wound the opposite way, so they subtract on their own. Concave shapes, holes and separate islands all split exactly. Your score is how far your piece is from the goal (50%, or 33.3% on ⅓ days):

$$\text{error} = \left|\, 100 \cdot \frac{A_{\text{left}}}{A_{\text{total}}} - 50 \,\right|$$

- **The server decides the score.** The client only sends the line; the server re-measures it. Each player gets one saved cut per puzzle (`HSETNX`).
- **Cheap at any scale.** The crowd overlay uses a 400-slot rolling sample, the histogram is a set of counters, and the top-cuts board is a sorted set.
- **Local harness.** An in-memory Redis plus 600 simulated players let us tune the game without a Reddit account. Unit tests cover the geometry and the game rules.

## Challenges we ran into

- **Concave shapes and holes.** Our first splitter only handled convex shapes. Switching to signed-area clipping made every case exact, including donuts and two islands.
- **Freehand shapes.** Players' loops are noisy and can cross themselves. We simplify the loop (split at the farthest point, then Ramer–Douglas–Peucker), check that it's a simple polygon, and fit it to the board.
- **Making the crowd readable.** Hundreds of lines turn into noise fast. Very thin, low-opacity strokes turned the noise into the "string art" that became the signature moment.
- **One gesture on every device.** The same drag, nudge and commit had to feel right on phones, desktop and keyboard.

## Accomplishments that we're proud of

- A rule you learn in two seconds and still can't master.
- The crowd reveal. Seeing hundreds of cuts layered over your own is the moment people screenshot.
- A daily that maintains itself: generated shapes, automatic posts, and players making new content.

## What we learned

- On Reddit, the daily game is only half the product. The other half is the conversation under the post.
- Showing everyone's attempts gives a solo puzzle social pull without any real-time multiplayer.

## What's next for One Cut

- Weekly and monthly leagues, and head-to-head "same shape" challenges in comments.
- Featuring the best player-made shapes as the Sunday Special.
- New goals such as cutting off ¼, and two-cut weekends.
