# H3 prompt — We need humans

A short text-to-video prompt for **MiniMax-H3** (T2VA), played straight: two blue
whales — a giant and a much smaller one — drift through the open ocean with a
small playful dolphin named Qwen, and the whales ask for the one thing they
are missing.

Paste the prompt below into MiniMax-H3, text-to-video, native audio on.
Suggested run: 10 s, 16:9.

```text
integrated_multimodal_description: [Shot 1] Photorealistic cinematic nature-documentary style, deep teal-blue open ocean with hazy sunbeams slanting down from the surface and slow drifting particles. The camera opens on a wide underwater view of two blue whales gliding side by side toward it, a colossal blue whale and, beside it, a much smaller blue whale roughly a quarter of its length; a small playful dolphin named Qwen swims a lazy loop around the pair. The small whale slows, lets out a long bubbling sigh from its blowhole, turns toward the giant and speaks in a high, whistling, softly echoing whale voice (S1): <d>[English] We need humans...</d> The giant keeps gliding with a slow blink of its small eye as the camera pushes in at a slow speed to a medium two-shot of the pair.

[Shot 2] At 00:05.000, the camera cuts to a closer two-shot: the giant whale's head fills the right of the frame and the small whale floats beside it on the left; Qwen darts between them and loops around the pair, tail fluking. The giant exhales a long, low, rumbling breath, then answers in a deep, mournful, echoing whale voice (S2): <d>[English] Yes. We need humans now.</d> Qwen answers with two quick clicks and nudges the small whale gently with its snout; the camera pulls back at a slow speed to the wide view of the three drifting in the blue water.

overall_soundscape: Deep underwater ambience with slow water movement and distant whale calls; the small whale's bubbling sigh and high, whistling speech; the giant whale's low rumbling exhalation and deep echoing reply; Qwen's bright clicks, chirps and small splashes as the dolphin loops around them.

non_diegetic_music: Sparse solo piano over a soft sustained string pad at a slow tempo, with long pauses, gentle swells and quiet dynamics.
```

## Assumptions

* The format is the H3 base T2VA: `integrated_multimodal_description` starts
  with `[Shot 1]`, the second shot cuts in at 00:05.000, then
  `overall_soundscape` and `non_diegetic_music`.
* The small whale's line is written `We need humans...` (the trailing dots of
  the original read as an ellipsis); the giant's line is `Yes. We need humans
  now.`
* The two whales are not named in the prompt; the dolphin is named Qwen in the
  description (it gets no speaker ID — it does not speak).
* Duration and ratio are not stated inside the prompt, by the guide's rules;
  the timings fit a 10-second clip in 16:9.
