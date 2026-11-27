# Dino Dig

Brush away the sand and wake up a dinosaur. A multiplayer starter game from [Multiplayer Agent](https://multiplayeragent.com): 2D, co-op, 1–6 players, for little kids (ages 2 to 5) playing with a grown-up or a sibling on another phone or tablet. A friendly mole and crab help when nobody else is there.

![Dino Dig](poster.jpg)

## How it plays

Your child rubs the sand with a finger to uncover dinosaur bones and little treasures (a shell, a coin, an old boot, a spiral shell, a gem). A picture of the dinosaur in the corner fills with colour as the bones show. When most of them are uncovered, the bones glow, rattle together and turn into a living, smiling dinosaur that roars a little song, stomps around with confetti and walks off. Then a new pit slides in with a different dinosaur: a T-rex, a triceratops, a stegosaurus, a long-neck, a pterosaur, an ankylosaur or a baby in its egg.

No reading needed, and nobody can lose: there is no score, no timer and no wrong move. A drawn hand shows what to do at the start and whenever the screen sits untouched for a while.

**Controls:** Rub or tap with one finger (or several); the mouse works too.

## Make it yours in the Game Builder

Open the [Game Builder](https://multiplayeragent.com), choose **Start from a starter game** and pick Dino Dig. It opens as version 1 in your studio, ready to play and publish. Then ask for changes, for example:

- Make it a beach where you dig up pirate treasure instead
- Add a purple dinosaur with spots, my child's favourite
- Make the dinosaur dance longer before it walks off

## Run it yourself

1. Get a free publishable key (`pk_…`) at [multiplayeragent.com](https://multiplayeragent.com).
2. In `index.html`, put it in place of `pk_REPLACE_ME` in the `MP_CONNECT` block.
3. Open `index.html` in a browser. No build step and no server needed.

Without a key it still runs, offline with the mole and the crab.

## How it is built

- One `index.html`. The comment at the top of the script maps the code and explains the multiplayer.
- **Bots:** A mole and a crab brush slowly and leave the fun to your child; on their own they still uncover a dinosaur in about a minute.
- **Live sync:** You see each other's fingers as animal buddies, and the sand they brush away, at once.
- **Host-run rounds:** One player's browser keeps the sand and the dinosaur; if it leaves, the next takes over.
- Each dinosaur is a short list of simple shapes in `DINOSAURS`, drawn once as bones and once as the living animal, so adding one is adding an entry.
- It collects nothing: no names, no chat, no scores, no logins. Each player is an animal buddy with a colour.
- `?attract` runs it offline with the buddies digging fast. The preview video is recorded from it.

## License

MIT.
