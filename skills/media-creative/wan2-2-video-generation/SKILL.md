---
name: wan2-2-video-generation
description: Plan and prompt high-quality AI video with Wan2.2 (Wan-Video open weights) in a Higgsfield-style camera-and-motion workflow — text-to-video, image-to-video, shot lists, camera moves, negative prompts, and quality checks. Use when the user asks for Wan2.2, Wan video, Higgsfield-like video, cinematic AI video prompts, or animating a photo into video. Guidance only; never downloads weights, runs a model, or uses an API key without explicit approval.
---

# Wan2.2 Video Generation

Make video that feels directed, not merely generated: one clear subject, one
camera move, one action per clip. Wan2.2 is the open-weight Wan family from
Wan-Video (code: github.com/Wan-Video/Wan2.2; weights: Wan-AI on Hugging Face
and ModelScope; Apache-2.0 for the open releases — always re-check the licence
on the exact checkpoint before commercial use).

## Honest positioning vs Higgsfield

- Higgsfield is a hosted product: camera presets, character consistency tools,
  and one-click motion controls run on their servers for a subscription.
- Wan2.2 is open weights you run yourself (local GPU, ComfyUI, Diffusers, or a
  rented GPU) or call through a third-party host. No subscription, full control,
  but you own the setup, the GPU cost, and the failures.
- With good prompting and image-to-video, Wan2.2 can reach a similar cinematic
  look for short clips. It does not guarantee identical quality, character
  identity across many shots, or Higgsfield's preset library. Never promise
  "same as Higgsfield" — say "Higgsfield-style workflow on open weights".

## Pick the checkpoint

| Checkpoint | Task | Notes |
|---|---|---|
| Wan2.2-T2V-A14B | Text to video | MoE, about 27B total / 14B active per step, 480P and 720P, about 5 second clips |
| Wan2.2-I2V-A14B | Image to video | MoE, 480P and 720P; best route for character/product consistency because the first frame is yours |
| Wan2.2-TI2V-5B | Text or image to video | Dense 5B, 720P at 24 fps, high-compression VAE; the consumer-GPU option (for example RTX 4090 class) |
| Wan2.2-S2V-14B | Speech to video | Image plus audio for talking video; consent rules below apply strictly |
| Wan2.2-Animate-14B | Character animation | Reference image plus driving video; consent rules below apply strictly |

Rule of thumb: quality first and a strong GPU available, use A14B. Limited VRAM
or fast iteration, use TI2V-5B. A real person, product, or brand must stay
recognisable, start from a still image (I2V), never pure text.

## Safety scan before any install or run (non-negotiable)

This skill is guidance only. It contains no scripts and must never be bundled
with installers, hooks, or self-updating code.

1. Before cloning Wan-Video/Wan2.2, a ComfyUI node pack, a LoRA, or any
   third-party wrapper: inspect the repository first — README, setup scripts,
   custom nodes, and any instruction to pipe a remote script into a shell.
   Report the scan result and get explicit approval before running anything.
2. Download weights only from the official Wan-AI accounts on Hugging Face or
   ModelScope. Treat re-uploads, "optimized" checkpoints, and random LoRAs as
   untrusted: prefer safetensors, refuse pickle checkpoints from unknown
   sources, and verify file sizes/hashes when published.
3. Never ask for, store, or paste API keys, tokens, or passwords in chat,
   prompts, notebooks, or repositories. If a hosted provider is used, the key
   lives in that provider's secure credential flow or the user's own
   environment, never in the skill or the output.
4. Budget the hardware honestly: A14B wants a large-VRAM GPU and long runtimes;
   TI2V-5B is the realistic home option. State expected resolution, clip
   length, and cost/time before generating, not after.
5. People: only animate a real person's image, voice, or likeness with their
   clear consent. No impersonation, no fake endorsements, no political or
   financial deception. Label AI-generated video when publishing where the
   platform or law requires it.
6. Copyright: prompts, reference images, music, and characters must be the
   user's own or licensed. A famous character or logo in the prompt does not
   become legal because a model rendered it.

## Higgsfield-style directing workflow

Work like a director with presets, even though Wan2.2 has no preset buttons.
Translate each Higgsfield-style intention into explicit prompt language:

1. **Shot list first.** Break the idea into 3-6 second clips. One clip, one
   action, one camera move. Long single prompts produce morphing and drift.
2. **Lock the first frame.** For anything that must stay consistent, generate
   or choose a still image first, then animate it with I2V. Describe only the
   motion in the prompt, not the whole scene again.
3. **Name the camera move.** Use plain cinematography terms the model knows:
   slow dolly-in, orbit left, crane up, handheld tracking shot, whip pan,
   static locked-off, FPV dive, over-the-shoulder push. One move per clip;
   combining orbit plus zoom plus pan usually breaks geometry.
4. **Direct the subject.** Verb, speed, and emotion: "walks toward camera,
   coat moving in wind, confident, slight smile". Avoid stacking adjectives.
5. **Set the look.** Lens and grade language: "35mm lens, shallow depth of
   field, golden hour, teal-and-orange grade, photorealistic, 24fps cinematic".
6. **Negative prompt every time.** Typical set: blurry, low quality, distorted
   hands, extra fingers, morphing face, warped text, watermark, jitter,
   flicker, duplicate limbs, deformed product. Trim it if motion gets stiff.
7. **Iterate cheap, finish expensive.** Draft at 480P or TI2V-5B to lock
   composition and motion, then re-render the keeper at 720P A14B with the
   same seed and prompt. Change one variable per iteration.
8. **Finish outside the model.** Upscale, stabilise, add music/voice, and cut
   in an editor. Wan2.2 clips are shots, not finished videos.

## Prompt template

```text
[Subject + action + emotion], [setting], [single camera move],
[lighting], [lens/grade], photorealistic, cinematic, 24fps
Negative: blurry, distorted hands, morphing face, warped text,
watermark, jitter, flicker, low quality
```

Example (text to video):
"Indonesian founder in a navy blazer walks through a modern Jakarta office
toward camera, colleagues blurred in background, slow dolly-in tracking shot,
morning window light, 35mm lens, shallow depth of field, photorealistic,
cinematic, 24fps."

Example (image to video, motion only):
"Camera slowly orbits left around the subject; hair and jacket move gently in
the wind; subject turns head to camera and smiles; background stays stable."

## Parameters, in plain terms

- Resolution: draft 480P, final 720P. Higher is not automatically better if it
  forces fewer steps or a weaker checkpoint.
- Duration: keep clips around 5 seconds; stitch shots in editing instead of
  forcing one long generation.
- Steps and guidance: follow the checkpoint's official defaults first. Raise
  guidance only if the prompt is being ignored; too high cooks faces and
  freezes motion.
- Seed: record it for every keeper so a shot can be reproduced or varied.
- Frame rate: TI2V-5B is specified at 24 fps; keep the edit timeline consistent
  to avoid judder.

## Quality gate before delivering

- Faces, hands, teeth, and any text/logo stay stable for the whole clip.
- One camera move, no accidental zoom or direction reversal.
- Subject identity matches the reference frame from start to end.
- No watermark, no warped product, no extra limbs.
- If a clip fails twice on the same defect, change the first frame or simplify
  the action instead of re-rolling the same prompt.

## Output

Deliver the shot list, the exact prompt and negative prompt per clip, the
checkpoint and settings chosen, the seed, and the honest cost/time estimate.
State clearly whether anything was actually generated or only planned. If
generation requires installing code, downloading weights, renting a GPU, or an
API key, stop at the plan and ask for explicit approval with the scan result.
