# Little Ty: catch-up for a new chat

I'm making "Little Ty," an animated comedy reel series about my own childhood in Elkhart, Indiana, in the early 2000s. Another chat wrote the next episode scripts with me. Get up to speed from this, then help me make the episodes.

## Where everything is
- Repo `lrkfitty/createflow-enterprise`, branch **`claude/beautiful-gates-u63r2t`**. Run `git fetch origin claude/beautiful-gates-u63r2t` and check it out or merge it first. It has all the Little Ty work, including the local session's character and set designs.
- `little_ty/cast.json`: the locked art style and cast, plus the set designs. `execution/cartoon_sheet.py` generates sheets from it with Atlas Cloud.
- `little_ty/episodes/`: the scripts. Each one has a timed shot list, every line, a list of what each character records, and how to perform each line.
- Questionnaire answers: https://claude.ai/artifact/JioM5G1CKWRKF1hhaY86d6, collection `answers`. Only the show, Ty, Mom, Dad and Stepdad sections are filled in.

## The show
- Little Ty (me, about 10) talks straight to camera, Malcolm in the Middle style, with real dialogue between the characters.
- The tone is Everybody Hates Chris, Martin and The Boondocks. Grown rating with real cussing. About 60-second 9:16 reels.
- Every episode opens with a storytelling hook like "I remember being little…" **It's the 2000s, not the 90s.** Never say "90s" in a hook.
- Mom's "Mm-hm" always gets a cash-register KA-CHING. It's a running gag from episode 1.
- Cast: Little Ty (Tyree), Mom (Neicy, a hairstylist), Tony (stepdad, ex-con turned preacher), little brother **Tev** (8), little sister **Tara** (7), Grandma, Grandpa, Auntie, cousins Tub and Monty, and Dad (Al), who is voice only.
- **Everyone has a character sheet except my two uncles.** The old placeholder names Dre and Kiki are gone.

## Episodes (numbering is mine)
- **Ep 01 "The Tab":** done earlier.
- **Ep 02 and 03:** made in another chat. They aren't in the repo.
- **Ep 04 "The Chain" (`ep04_the_chain.md`), final.** My real dog story: a dog on a chain at the court behind Grandma's house. I heard the chain stop rattling and outran everybody, cleared Grandma's fence, flipped over a dirt pile and kept running.
  - The dog is a big, solid-black German Shepherd with no tan.
  - Monty's line is "Dang, that nigga GONE!" and Tub's is "When the hell he get that FAST?!"
  - The hook is "Everybody who grew up in the 2000s got a 'getting chased by a dog' story. Do kids even get chased by dogs anymore?"
- **Ep 05 "On My Way" (`ep05_on_my_way.md`), final.** Dad says "I'm 'bout to be on my way." I wait at Grandma's window. Grandpa gives me his chair, and when Nick at Nite's *Roseanne* comes on at 9, I know he's not coming. I ask Grandma why, and she encourages me. My last line: "My daddy loved me. And *Roseanne* comes on at 9."
  - Show only the TV's glow, with no real show footage or logos.
- **Ep 06 "The Shop" (`ep06_the_shop.md`), final.** Errand boy at Mom's salon, then giving a girl advice at school.
  - Line 8: "I just couldn't get the one I wanted to be my girlfriend."
  - Miss Bernice: "Baby, you can't be her therapist AND her boyfriend. Pick one." Then Mom: "Mm-hm." KA-CHING.
  - Never have anyone say Ty talks like a woman.
- **Ep 07 "Teaching Tony" (`ep07_teaching_tony.md`), not reviewed yet.**

## Budget
I have **$25 on Atlas Cloud for Magi-2** video, listed at $0.08 per second of video, so about 310 seconds. Four 60-second episodes are about $19, which leaves about 70 seconds for redos. Every clip is at least 4 seconds, so combine short shots. Recheck the live price, and get my OK before spending anything.

## Next steps
1. **My voice recordings.** I recorded "The Shop," "On My Way" and "The Chain" (two parts). They're raw takes of about 3–4 minutes each with every character, so there are probably several takes per line. I'll upload them here.
   - Transcribe them with timestamps.
   - Match each take to its line in the script, pick the best take, and cut one clip per line, named by episode, line number and character.
   - Then group them by character for ElevenLabs Voice Changer.
   - Tell me about any line I missed or that doesn't match the script.
   - The other chat tried local `faster-whisper` (small.en). PyAV choked on .m4a, so decode with ffmpeg into numpy first.
2. **New designs.** The black German Shepherd and the court behind Grandma's house for "The Chain." The three shop ladies and the girl at school for "The Shop." A front-window angle on Grandma's living room for "On My Way."
3. **Build the episodes** with Magi-2 on Atlas, timed to the voice clips.

Don't use Higgsfield. I don't use it.
