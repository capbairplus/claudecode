---
name: feedback-ai-film-shot-based
description: The 道士下山 lesson for AI short films (2026-12-08): splitting by scene and making each one 15s in a single pass produced an unwatchable film. Work shot by shot, generate several takes, and watch at real speed.
metadata:
  type: feedback
---
In the 《道士下山》 project (Tela i2v, 9 scenes × 15s each, each generated in a single pass and joined with fade-to-black), the user's verdict was "真是不能看" (really unwatchable).

**Why:**
- Each 15s prompt held 4–5 shots and actions. The model rushed through them, and the key action happened out of frame or blurred away:
  - In the market fight, the people sent flying are never shown.
  - In the duel, the sword never breaks and is just stuck in the snow.
  - In the bamboo-grove fight, the hero is missing from the close-ups.
- Scene 2's four-seasons montage came out as spring only.
- Every scene faded to black, so the film felt like a slideshow. There was no music, the subtitles were tiny, and the story was carried by subtitles.
- I declared the film "all good" after looking at only 6 frames per scene. I never watched at real speed or listened to the audio.

**User follow-up (same day): "你蒙太奇過頭了, 不知你在拍什麼"**
The root cause is montage overload:
- Each scene jumped through 4–5 moments, and 9 scenes changed location 9 times.
- The prompts split each clip by time ("0-3s … 3-7s …"), which pushed the model into cutting.
- The viewer never had time to follow anything.

Splitting into more, shorter shots would fragment it even further. The right fix is the opposite:
- One clip is one continuous take: one place, one thing happening, one simple camera move.
- Use fewer scenes and fewer fights, so the viewer can follow cause and effect.

**How to apply:**
- First priority: one clip = one continuous take, one place, one event. Don't write time-coded prompts. Cut scenes and fights so the story can be followed.
- Split by shot, not by scene. Each shot is 3–5s and contains only one action, and each shot gets its own start frame.
- For key moments (the sword breaking, people flying), use first and last frames (fl2v) to pin down the result.
- Generate 2–3 seeds per shot and pick the best.
- Cut hard within a scene. Add a music bed. Make subtitles larger.
- Check at least 2fps over the whole clip, plus a playback at real speed. Before handing it over, tell the user plainly what is missing; don't call it "合格" (passed).

Related: [[feedback-fullres-anatomy-check]], [[telacard-project]]
