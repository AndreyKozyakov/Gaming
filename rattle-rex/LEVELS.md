# Rattle Rex: level plan

Working design notes for the nights after the trial build. Night 1 is playable; Nights 2–5 are ideas to pick from, not commitments.

## Ground rules for every night

- **One new move or mechanic per night.** Beginner mode teaches it with tips the first time it matters; Hard mode assumes you know it.
- **Everything edible has a skeleton.** If something has no bones, the joke is about that (see the Megalodon).
- **Same tone:** dark museum, real danger, but the staff and the exhibits are idiots.
- **A boss with a readable pattern:** each attack is telegraphed (red floor, aim circle, a line of dialogue), and there's a clear moment to hit back.
- **Running gags carry across nights:**
  - Gary's 31 years without a raise.
  - J4-N1T0R's devotion to its mop.
  - The Dodo's extinction counter, which goes up by one every night.
  - Rex's tag `#47`.

## Night 1: Hall B, Prehistoric (built)

| | |
|---|---|
| New mechanic | Chomp, Rattle roar, Milk Rage |
| Critters | Nugget the chicken, Gill-bert the fish, the Dodo |
| Staff | Gary the night guard (flashlight), J4-N1T0R the cleaning robot (vacuum) |
| Boss | **Moby-Dead**, a whale skeleton that rains teeth, sweeps its tail, and slams its head into the floor |

## Night 2: The Egyptian Wing

The museum's mummies are skeletons too, just gift-wrapped.

| | |
|---|---|
| New move | **Tail Whip.** Spin to unwind bandages. Wrapped enemies can't be chomped until you whip them. It also knocks lids off sarcophagi to open shortcuts. |
| Critters | Mummified cats (whip them, then chomp; they land on their feet, which are bones). Scarab beetles: "EXOSKELETON: still counts." |
| Hazards | Sand pits that slow you, sliding sarcophagus lids as moving platforms, a dart trap the museum labelled "decorative". |
| Staff | Gary is back with a UV blacklight: a wider beam, but it makes your bones glow so you can't hide in the dark. |
| Boss | **Ramses the Reupholstered**, a pharaoh mummy who is 80% bandage. Each phase you whip off a layer and he gets faster and more embarrassed. Final phase: just a skeleton in sunglasses. |
| Jokes | The gift shop sells his bandages as scarves. Rex: "Wrapped food is still food." |

## Night 3: The Ocean Hall (flooded)

A pipe burst. Gary was "fixing" it.

| | |
|---|---|
| New mechanic | **Underwater walking.** Bones don't float, so Rex walks along the bottom, and his jumps are slow and floaty. There's no air meter: "No lungs. No problem." |
| Critters | Schools of fish skeletons that scatter, crabs that pinch your toes (exoskeleton again), and Gill-bert's extended family. |
| Hazards | Currents that push you, electric eels (alive, so not edible, just shocking), and the drain, which pulls you in like J4's vacuum. |
| Staff | **J5-SQU33G33**, J4's waterproof cousin with a squeegee. It drains water to strand you. |
| Boss | **Megalo-DONE.** Megalodon cartilage doesn't fossilise, so this boss is only a giant floating jaw. It bites in patterns you read from the bubbles. Hit it when it bites the floor and gets stuck, a callback to Moby-Dead's slam. |
| Jokes | Whale-sized plaque: "Moby-Dead: on loan to physiotherapy." |

## Night 4: The Medical Wing / X-ray Lab

The anatomy classroom, where the bones have opinions.

| | |
|---|---|
| New mechanic | **X-ray zones.** Standing in an X-ray beam shows invisible glass platforms and hidden critters, and shows *you* to the staff. You move between visible-but-exposed and hidden-but-blind. |
| Critters | Lab rats, pigeons that got in through a window, and a skeleton goldfish from the staff room. |
| Staff | **Dr. Femur, Night Curator**, who carries a reassembly kit and rebuilds defeated enemies wrong: Gary with a dodo head, J4 with chicken legs. Each mix-up gets new behaviour. |
| Rival | **Mr. Bones**, the classroom teaching skeleton. He races you to critters and steals your calcium unless you chomp first. |
| Boss | **Frankenstack**, a skeleton built from every exhibit in the museum. Each phase swaps parts: giraffe neck (long reach), dodo body (slow, explodes into feathers that aren't there), T-rex arms (useless; the boss is embarrassed and pauses). |

## Night 5: The Gift Shop, then Sunrise

Finale. At 6 AM the exhibits have to be back on their plinths or they get sold as souvenirs.

| | |
|---|---|
| New mechanic | **The clock is real.** The level is a race back to Hall B before sunrise. Daylight creeps in through the windows, and standing in it freezes you for a moment. |
| Hazards | Conveyor belts at the till, shaking snow globes, shelves of plush Rexes that look like you (the staff chase the wrong one). |
| Boss | **Gary, at last.** He finally got a raise, and spent it on the **Zamboney**, a ride-on floor polisher. Phases: polish lanes (slippery), spray wax (sticky), and a boost charge. Beat him and he slumps on the bench: "Thirty-one years. You know what? Take the gift shop." |
| Ending | Rex makes it back to his plinth at 05:59 and freezes mid-pose. The morning cleaner moves his tag from `#47` to `#1`. |

## Systems that run across nights

- **Night select** on the title screen, unlocked one at a time, with each night remembering your best calcium.
- **Calcium as currency** at a "Lost & Found" between nights:
  - One extra spare rib.
  - Longer Milk Rage.
  - Rattle roar with a wider radius.
  - Cosmetic hats left behind by visitors (a baseball cap, a museum lanyard, a party crown).
- **Three Lost Bones per night:** Rex's missing toe bones, hidden off the main path. Collect all 15 for a bonus ending where Rex finally has ten toes, which is two too many for a T-rex.
- **Difficulty:** Beginner gets tips for each night's new mechanic and a gentler boss; Hard remixes the boss (Moby-Dead's teeth fall during the tail sweep, and so on) and adds extra staff.

## Build notes

- The game is one `index.html` of about 2,500 lines. Adding nights works best if each night becomes **level data** (platforms, critters, staff, boss, signs) plus any new creature code, with a shared engine. That's the first refactor before Night 2.
- Physics runs in fixed 1/120 s steps, so every night behaves the same on phones and desktops. Keep platform tops within the 214 px jump; aim for at most about 170 px between floor and top so jumps feel comfortable.
- Concept art for each night can come from Magnific first (one scene, one character sheet, one boss), as with Night 1.
