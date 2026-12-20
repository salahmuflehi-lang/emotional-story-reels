# Emotional Story Reels

## Find the emotional core

- Start from a feeling people already carry, such as regret, waiting, grief, gratitude or love for a parent.

- Give the main character someone specific to lose, miss or reach in time. A lesson alone is not emotional enough.

- Choose one visual symbol that carries the whole story without explanation, such as two cups and an empty chair, a draining battery, an unplayed voice note or a father's walking stick.

- Plant the symbol in the first three seconds and pay it off in the final shot. The hook and the ending should rhyme.

- End with one concrete action the viewer can take today, such as call them today. Sharing the reel should feel like saying that action to someone.

- Keep invented stories honest. Label supernatural premises as fiction and never present an invented story as a true event or a religious narration.

## Write in casual global English

- Write dialogue in short, simple, casual English that anyone in the world can follow, even with the sound off.

- Keep each spoken line under about ten words. Let faces, silence and the symbol do the heavy work.

- Give an elder character warmth and a gentle accent rather than heavy dialect. Identity can stay in clothing, setting and one line of the home language on the end card.

- Write the full script before generating anything. Include shot numbers, timings, exact dialogue, captions, sound cues and the end card text.

- Leave silence after the most painful line and before the end card. Silence is where viewers feel it.

- Show the user the script and storyboard for approval before spending generation on clips, unless the user asked to go straight to animation.

## Storyboard for consistency

- Lock each character in one sentence covering age, face, hair or head covering, clothing colours and one signature prop. Repeat that sentence in every image and video prompt.

- Generate a character reference sheet first when a character recurs across stories. Pass it as a reference image for every later frame.

- Generate the storyboard as one contact sheet with numbered panels when the user wants to see the whole story at once. Ask for no text in the panels apart from numbers.

- Crop panels from the contact sheet into individual vertical frames for animation. Clean any panel number or inset artifact from the top corner before using a frame as an opening keyframe.

- Check every frame for face and clothing consistency, extra people, extra props and readable text. Regenerate a frame that breaks continuity before animating it.

## Animate the clips

- Animate one shot per clip, vertical 9:16, using the storyboard frame as the exact opening frame.

- Put the exact dialogue line in the prompt in quotation marks, with voice direction such as warm, tired, whispering or smiling through tears.

- State the sound design per shot, including where music must not play. Real sounds such as a kettle, rain or a phone buzz often beat music.

- Ask for no generated text, captions or watermark in every clip. All text is added later in editing where it can be spelled correctly.

- Respect generation limits. At most six clips can generate at once, and heavy use in one day can trigger a rate limit with no stated reset time.

- When a rate limit hits, stop instead of retrying in a loop. Save the frame and prompt, tell the user plainly, and schedule a later retry or test with a single shot.

- Record every video ID and its status in the script file so a later session can resume without regenerating finished clips.

- Send each finished clip to the user as it lands, with one or two sentences on what they will see and hear.

- Say clearly when generated dialogue could not be verified word for word, and ask the user to listen before final assembly.

## Assemble the film

- Stitch clips in shot order with ffmpeg, normalising to 720 by 1280, 24 frames per second and stereo audio.

- Render captions and graphics as transparent PNG overlays with Python and Pillow, then composite them with ffmpeg overlay filters timed per shot.

- Use big clean English captions in the bottom third, white text on a soft dark pill. Caption dialogue and the few story texts only, not every moment.

- Check font glyph coverage before rendering. Some Arabic fonts lack Latin letters, the percent sign and ellipses, which render as boxes. Use a font that covers the script you are writing.

- Auto shrink caption text that would run past the frame edges.

- Add the end card text in editing over a calm area of the final shot, with the account handle under it.

- Fade in at the start and out at the end, and normalise loudness so quiet dialogue stays audible.

- Extract check frames from the finished film and inspect them for caption spelling, glyph boxes, overlay placement and character consistency before delivering.

- Deliver the finished vertical film in the same message that says it is ready, with the posting caption, hashtags and a pinned comment question.

## Worked examples

- Read `references/examples.md` beside this file for two completed story structures, one wisdom led and one emotion led, and for the caption and prompt patterns that worked.
