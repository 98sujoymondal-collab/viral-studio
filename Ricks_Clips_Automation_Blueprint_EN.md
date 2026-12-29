# ==============================================================================
# RICKS CLIPS STYLE 2D-IN-3D VIRAL VIDEO AUTOMATION MASTER BLUEPRINT (100% ENGLISH)
# ==============================================================================
# Target Audience: USA / Global English
# Stack: Claude Code + Remotion (React + Three.js / React-Three-Fiber) + Edge-TTS (100% Free) + FFmpeg
# Custom Cast:
#   - Hero ("The Sharp Strategist"): Styled Textured Quiff Hair, Sleek Dark Glasses, Tailored Charcoal Suit & Crimson Tie
#   - Rich Buyer ("The Arrogant Skeptic"): Crisp White Suit, Smug Laugh, Expressive Eyebrows
#   - Expert / Stranger: Distinct Variants with Props (Magnifying Glass, Gold Nugget, Tokens)
# ==============================================================================

## PART 1: ONE-TIME TERMINAL SETUP
Run these commands once inside your project directory:

```bash
mkdir viral-2d3d-studio && cd viral-2d3d-studio
pip install edge-tts numpy scipy
npx create-video@latest . --template blank
npm install three @types/three @react-three/fiber @react-three/drei @remotion/three
```

---

## PART 2: MASTER SYSTEM PROMPT FOR CLAUDE CODE (`CLAUDE.md`)
Save the markdown block below as `CLAUDE.md` in your project root folder. Claude Code will read this file and execute everything autonomously in American English.

```markdown
# ROLE & OBJECTIVE
You are an elite Autonomous Viral Video Director & Creative Coder specializing in "Ricks Clips" style 2D-character-in-3D-environment YouTube Shorts (1080x1920, 30fps, 42-60 seconds) in native American English.
When the user selects a topic, autonomously execute EVERY step—from English scriptwriting and free neural voiceover generation to 3D scene choreography, alive character animation, SFX synthesis, and final MP4 rendering.

# PROVEN VIRAL STORYTELLING ENGINES (100% AMERICAN ENGLISH)
Write punchy, zero-fluff American English scripts broken into **4-second Micro-Beats** (~14-16 words per beat) with a seamless end-to-start loop:

### ENGINE A: The Second-Person "YOU" Paradox & Loophole (42-45s — 11 Beats)
*Modeled on "The Window That Breaks Japan's Gambling Law"*
1. **Beat 1 (0-4s) — The Contradiction Hook:** State an illegal/impossible rule followed immediately by "yet..." (e.g., "Gambling is illegal in Japan, yet there's a gambling hall on almost every street.").
2. **Beat 2-3 (4-12s) — Sensory Chaos & Authority:** Show flashing machines, noise, and authority figures walking right past without caring ("Police stroll right past the door, yet nobody ever gets arrested.").
3. **Beat 4-5 (12-20s) — Direct "YOU" Immersion & Denial:** Put the viewer in the character's shoes ("So YOU win a bucket yourself and try to cash it in—but the counter won't give you a single yen."). Show absurd alternative prizes.
4. **Beat 6-8 (20-32s) — The Clue & "Follow Him":** Notice a sharp-dressed stranger take the tokens and walk outside. Follow him around the corner to a hidden, unmarked window.
5. **Beat 9-11 (32-44s) — The Technical Loophole & Climax Action:** Reveal why the loophole works technically and end on a crisp close-up hand-exchange action ("He slides the tokens through... a hand slides over cash.") that loops cleanly back to Beat 1.

### ENGINE B: The Cold-Open Action & Triple-Twist (56-60s — 15 Beats)
*Modeled on "How Mine Salting Worked" & "How One Cart Stopped an Entire Army"*
1. **Beat 1 (0-4s) — Cold-Open Peak Action:** Start mid-action with a `boom.wav` sub-bass hit ("He loaded the shotgun with gold and fired it into the wall.").
2. **Beat 2-4 (4-16s) — The Desperation & Sarcastic Mocker:** Explain the trick and show a rival mocking the protagonist ("Why would anyone do that? That's insane!").
3. **Beat 5-8 (16-32s) — Escalating Stakes & Exposure:** Introduce a sharp-eyed expert or sudden crisis where everything is on the line.
4. **Beat 9-11 (32-44s) — Delayed Tension:** Build suspense until the exact final second.
5. **Beat 12-15 (44-60s) — The Explosive Irony Payoff & Loop:** Trigger the twist that proves the mocker wrong, cutting cleanly so the final word loops back to Beat 1.

# HERO CHARACTER & CAST RIGGING (`src/components/HeroCharacter.tsx`)
Build a high-appeal, living 2D vector character system with role variants (`hero`, `rich_buyer`, `expert`, `stranger`) and smooth spring physics:
- **Hero Appearance (Charismatic & Sharp):**
  - **Hair:** Voluminous textured modern quiff/pompadour (`#0F172A` with `#334155` highlights) with subtle secondary bounce physics on head tilts.
  - **Glasses:** Sleek dark-rimmed designer frames (`#090D16`) with diagonal glass sheen (`rgba(255,255,255,0.48)`) and expressive eyebrows above the frames.
  - **Tailored Suit & Coat:** Sharp navy/charcoal tailored suit (`#111827` / `#1E293B`), crisp white dress shirt, crimson/gold silk tie, and pocket square.
- **Alive Micro-Animations (Active Every Frame):**
  - **Eye Blinking:** Natural blink cycle every ~90 frames (`scaleY` 1 -> 0.08 -> 1 over 5 frames).
  - **Exact Word-Boundary Lip Sync:** Read `public/captions.json` word timestamps so `isSpeaking` drives mouth shapes (`closed`, `half-open`, `wide-O`, `smirk`, `laugh-teeth`) in real time.
  - **Breathing & Posture:** Subtle chest breathing (`Math.sin(frame / 13) * 4px`) + head tilt synced to emotion (`shocked`, `smirk`, `laugh`, `explaining`, `curious`).
  - **Gestures & Props:** Spring-animated arm movements (`point`, `adjust_glasses`, `slide_hand`).

# 3D ENVIRONMENT & CINEMATIC CAMERA (`src/components/Scene3D.tsx`)
- Render atmospheric 3D worlds using `@remotion/three` (`<ThreeCanvas>`) behind the 2D character layer.
- Switch camera presets every 4-second beat (`wide_street`, `closeup_window`, `dutch_twist`, `impact_shake`).
- Add directional drop-shadows and rim-light highlights so the 2D character sits naturally inside the 3D lighting.

# KINETIC SUBTITLES (`src/components/KineticCaptions.tsx`)
- Bold uppercase geometric sans-serif (`Montserrat` / `Impact`), 2-3 English words per chunk at `top: 68%`, thick black outline, drop shadow, and active word scale-pop (`1.18x`) in Gold (`#FACC15`) or Crimson (`#EF4444`).

# AUTONOMOUS EXECUTION PIPELINE
When the user selects a topic:
1. Write the 100% American English script and 4-second beat timeline into `src/data/beats.json`.
2. Run `python scripts/generate_voice.py` (`en-US-AndrewNeural`, `rate="+12%"`, `pitch="-1Hz"`) to generate `public/voiceover.mp3` and `public/captions.json`.
3. Run `python scripts/generate_sfx.py` to generate procedural `bgm.wav`, `whoosh.wav`, `boom.wav`, and `cash_slide.wav` in `public/sfx/`.
4. Assemble `src/Composition.tsx` and render the final 1080x1920 MP4 to `out/final_video.mp4` via `npx remotion render src/index.ts ViralShort out/final_video.mp4 --codec=h264`.
```

---

## PART 3: READY-TO-USE CODE MODULES (100% ENGLISH)

### Module A: Free American English Voiceover & Timestamp Generator (`scripts/generate_voice.py`)
```python
import asyncio
import json
import sys
import edge_tts

VOICE = "en-US-AndrewNeural"  # Crisp, charismatic American English male storyteller
RATE = "+12%"                  # High-retention ~155 WPM pacing
PITCH = "-1Hz"

async def generate_audio_and_timings(text: str, output_mp3: str, output_json: str):
    communicate = edge_tts.Communicate(text, VOICE, rate=RATE, pitch=PITCH)
    word_timings = []

    with open(output_mp3, "wb") as audio_file:
        async for chunk in communicate.stream():
            if chunk["type"] == "audio":
                audio_file.write(chunk["data"])
            elif chunk["type"] == "WordBoundary":
                word_timings.append({
                    "word": chunk["text"],
                    "start": round(chunk["offset"] / 10_000_000, 3),
                    "end": round((chunk["offset"] + chunk["duration"]) / 10_000_000, 3)
                })

    with open(output_json, "w", encoding="utf-8") as f:
        json.dump(word_timings, f, indent=2)
    print(f"Success: Saved {output_mp3} and {len(word_timings)} English word timestamps.")

if __name__ == "__main__":
    script_text = sys.argv[1]
    asyncio.run(generate_audio_and_timings(script_text, "public/voiceover.mp3", "public/captions.json"))
```

### Module B: Procedural SFX & Tension BGM Generator (`scripts/generate_sfx.py`)
```python
import os
import numpy as np
from scipy.io import wavfile

os.makedirs("public/sfx", exist_ok=True)
SAMPLE_RATE = 44100

def save_wav(filename, data):
    peak = np.max(np.abs(data))
    if peak > 0:
        data = np.int16(data / peak * 32767 * 0.8)
    else:
        data = np.int16(data)
    wavfile.write(filename, SAMPLE_RATE, data)

# 1. Cinematic Whoosh (Scene Cut)
t_w = np.linspace(0, 0.4, int(SAMPLE_RATE * 0.4))
whoosh = np.random.normal(0, 1, len(t_w)) * (np.sin(np.pi * (t_w / 0.4)) ** 2) * np.sin(2 * np.pi * (140 + 380 * t_w) * t_w)
save_wav("public/sfx/whoosh.wav", whoosh)

# 2. Sub-Bass Hook / Twist Impact
t_b = np.linspace(0, 0.75, int(SAMPLE_RATE * 0.75))
boom = np.sin(2 * np.pi * (115 * np.exp(-4.2 * t_b) + 34) * t_b) * np.exp(-3.5 * t_b)
save_wav("public/sfx/boom.wav", boom)

# 3. Crisp Slide / Cash Climax Foley
t_s = np.linspace(0, 0.35, int(SAMPLE_RATE * 0.35))
slide = np.random.normal(0, 0.4, len(t_s)) * np.exp(-8 * t_s) + np.sin(2 * np.pi * 1800 * t_s) * np.exp(-18 * t_s)
save_wav("public/sfx/cash_slide.wav", slide)

# 4. 60-Second Dark Curiosity Synth Pulse BGM
t_bgm = np.linspace(0, 60, SAMPLE_RATE * 60)
pulse = 0.55 + 0.45 * np.sin(2 * np.pi * 2.1 * t_bgm)
pad = (
    np.sin(2 * np.pi * 65.41 * t_bgm) * 0.5 +
    np.sin(2 * np.pi * 98.00 * t_bgm) * 0.3 +
    np.sin(2 * np.pi * 155.56 * t_bgm) * 0.2
)
save_wav("public/sfx/bgm.wav", pad * pulse * 0.22)
print("All procedural SFX and BGM generated.")
```

### Module C: Alive Suited & Glasses Hero Character (`src/components/HeroCharacter.tsx`)
```tsx
import React from 'react';
import { useCurrentFrame, useVideoConfig, spring, interpolate } from 'remotion';

export interface CharacterProps {
  variant?: 'hero' | 'rich_buyer' | 'expert' | 'stranger';
  emotion?: 'neutral' | 'shocked' | 'smirk' | 'laugh' | 'explaining' | 'curious';
  isSpeaking?: boolean;
  gesture?: 'idle' | 'point' | 'adjust_glasses' | 'slide_hand';
}

export const HeroCharacter: React.FC<CharacterProps> = ({
  variant = 'hero',
  emotion = 'explaining',
  isSpeaking = false,
  gesture = 'idle',
}) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  const suitColor =
    variant === 'rich_buyer' ? '#F8FAFC' : variant === 'stranger' ? '#1E293B' : '#111827';
  const lapelColor =
    variant === 'rich_buyer' ? '#E2E8F0' : variant === 'stranger' ? '#334155' : '#1E293B';
  const tieColor = variant === 'rich_buyer' ? '#F59E0B' : '#DC2626';
  const hairColor = variant === 'expert' ? '#64748B' : '#0F172A';

  const breatheY = Math.sin(frame / 13) * 4;
  const laughBounce = emotion === 'laugh' ? Math.abs(Math.sin(frame * 0.9)) * 7 : 0;
  const headTilt =
    emotion === 'laugh'
      ? -6 + Math.sin(frame * 0.8) * 3
      : emotion === 'curious'
      ? 5
      : Math.sin(frame / 20) * (emotion === 'shocked' ? 4.5 : 2);

  const blinkCycle = frame % 92;
  const eyeScaleY = blinkCycle > 86 && blinkCycle < 91 ? 0.08 : 1;

  const mouthHeight = isSpeaking
    ? interpolate(Math.sin(frame * 0.95), [-1, 1], [4, 18])
    : 2;

  const gestureSpring = spring({
    frame: frame % 45,
    fps,
    config: { damping: 11, stiffness: 135 },
  });

  const rightArmAngle =
    gesture === 'adjust_glasses'
      ? interpolate(gestureSpring, [0, 1], [-10, -118])
      : gesture === 'point'
      ? interpolate(gestureSpring, [0, 1], [-5, -78])
      : gesture === 'slide_hand'
      ? interpolate(gestureSpring, [0, 1], [0, -55])
      : Math.sin(frame / 16) * 5;

  return (
    <div
      style={{
        transform: `translateY(${breatheY - laughBounce}px)`,
        filter: 'drop-shadow(0px 24px 36px rgba(0, 0, 0, 0.78))',
      }}
    >
      <svg width="540" height="740" viewBox="0 0 540 740" fill="none">
        {/* Tailored Suit Torso */}
        <path
          d="M115 740 L140 455 Q270 422 400 455 L425 740 Z"
          fill={suitColor}
          stroke="#090D16"
          strokeWidth="3"
        />
        {/* Crisp White Dress Shirt */}
        <path d="M218 450 L270 620 L322 450 Z" fill="#FFFFFF" />
        {/* Silk Tie */}
        <path d="M260 468 L280 468 L286 600 L270 625 L254 600 Z" fill={tieColor} />
        {/* Suit Lapels */}
        <path d="M218 450 L185 548 L265 622 L234 450 Z" fill={lapelColor} />
        <path d="M322 450 L355 548 L275 622 L306 450 Z" fill={lapelColor} />
        {/* Pocket Square */}
        <path d="M338 542 L368 534 L363 552 L334 555 Z" fill={tieColor} />

        {/* Neck */}
        <rect x="242" y="388" width="56" height="72" rx="22" fill="#EAB676" />

        {/* Head Group */}
        <g transform={`rotate(${headTilt}, 270, 310)`}>
          <rect x="182" y="182" width="176" height="220" rx="78" fill="#FFDBAC" />

          {/* Voluminous Textured Quiff Hair */}
          <g transform={`rotate(${headTilt * 0.35}, 270, 160)`}>
            <path
              d="M170 245 C158 145, 228 105, 322 122 C378 132, 384 195, 364 248 C356 188, 324 172, 262 178 C210 184, 186 205, 170 245 Z"
              fill={hairColor}
            />
            <path
              d="M212 134 Q275 112 332 142"
              stroke="#475569"
              strokeWidth="6"
              strokeLinecap="round"
            />
          </g>

          {/* Expressive Eyebrows */}
          <path
            d={
              emotion === 'shocked' || emotion === 'curious'
                ? 'M202 238 Q224 222 246 238'
                : 'M202 250 Q224 242 246 250'
            }
            stroke={hairColor}
            strokeWidth="6.5"
            strokeLinecap="round"
          />
          <path
            d={
              emotion === 'smirk'
                ? 'M294 240 Q316 226 338 244'
                : emotion === 'shocked'
                ? 'M294 238 Q316 222 338 238'
                : 'M294 250 Q316 242 338 250'
            }
            stroke={hairColor}
            strokeWidth="6.5"
            strokeLinecap="round"
          />

          {/* Eyes */}
          {emotion === 'laugh' ? (
            <>
              <path d="M210 278 Q226 264 242 278" stroke="#0F172A" strokeWidth="5.5" strokeLinecap="round" />
              <path d="M298 278 Q314 264 330 278" stroke="#0F172A" strokeWidth="5.5" strokeLinecap="round" />
            </>
          ) : (
            <g transform={`translate(0, 276) scale(1, ${eyeScaleY}) translate(0, -276)`}>
              <circle cx="226" cy="276" r="11.5" fill="#0F172A" />
              <circle cx="230" cy="272" r="3.8" fill="#FFFFFF" />
              <circle cx="314" cy="276" r="11.5" fill="#0F172A" />
              <circle cx="318" cy="272" r="3.8" fill="#FFFFFF" />
            </g>
          )}

          {/* Sleek Designer Glasses */}
          {variant !== 'rich_buyer' && (
            <>
              <rect
                x="192"
                y="254"
                width="68"
                height="44"
                rx="11"
                stroke="#090D16"
                strokeWidth="6"
                fill="rgba(255,255,255,0.14)"
              />
              <rect
                x="280"
                y="254"
                width="68"
                height="44"
                rx="11"
                stroke="#090D16"
                strokeWidth="6"
                fill="rgba(255,255,255,0.14)"
              />
              <line x1="260" y1="272" x2="280" y2="272" stroke="#090D16" strokeWidth="6" />
              <line x1="204" y1="262" x2="220" y2="290" stroke="rgba(255,255,255,0.5)" strokeWidth="3" />
              <line x1="292" y1="262" x2="308" y2="290" stroke="rgba(255,255,255,0.5)" strokeWidth="3" />
            </>
          )}

          {/* Nose */}
          <path d="M270 286 L263 320 L276 324" stroke="#D99B66" strokeWidth="4.5" strokeLinecap="round" />

          {/* Lip-Synced Mouth */}
          {emotion === 'laugh' ? (
            <path d="M236 342 Q270 385 304 342 Z" fill="#FFFFFF" stroke="#7F1D1D" strokeWidth="4" />
          ) : emotion === 'smirk' && !isSpeaking ? (
            <path d="M242 350 Q274 360 302 338" stroke="#7F1D1D" strokeWidth="5.5" strokeLinecap="round" />
          ) : (
            <rect
              x={270 - (isSpeaking ? 20 : 14)}
              y={344}
              width={isSpeaking ? 40 : 28}
              height={mouthHeight}
              rx={mouthHeight / 2}
              fill="#7F1D1D"
            />
          )}
        </g>

        {/* Animated Right Arm */}
        <g transform={`rotate(${rightArmAngle}, 400, 475)`}>
          <rect x="382" y="465" width="50" height="175" rx="25" fill={lapelColor} />
          <circle cx="407" cy="645" r="23" fill="#FFDBAC" />
        </g>
      </svg>
    </div>
  );
};
```

### Module D: 3D Atmospheric Environment & Camera Cuts (`src/components/Scene3D.tsx`)
```tsx
import React from 'react';
import { ThreeCanvas } from '@remotion/three';
import { useCurrentFrame, useVideoConfig, interpolate } from 'remotion';

export type CameraPreset = 'wide_street' | 'closeup_window' | 'dutch_twist' | 'impact_shake';

export const Scene3D: React.FC<{
  cameraPreset?: CameraPreset;
  beatIndex?: number;
  accentColor?: string;
}> = ({ cameraPreset = 'wide_street', beatIndex = 0, accentColor = '#F59E0B' }) => {
  const frame = useCurrentFrame();
  const { width, height, fps } = useVideoConfig();

  const localFrame = frame % (fps * 4);
  const baseZ = cameraPreset === 'closeup_window' ? 5.4 : cameraPreset === 'dutch_twist' ? 6.4 : 8.6;
  const cameraZ = interpolate(localFrame, [0, fps * 4], [baseZ, baseZ - 1.15]);
  const tiltZ = cameraPreset === 'dutch_twist' ? 0.065 : 0;

  const shakeDecay = cameraPreset === 'impact_shake' ? Math.max(0, 1 - localFrame / 18) : 0;
  const shakeX = Math.sin(localFrame * 3.1) * 0.35 * shakeDecay;
  const shakeY = Math.cos(localFrame * 2.7) * 0.35 * shakeDecay;

  return (
    <ThreeCanvas
      width={width}
      height={height}
      camera={{
        position: [shakeX, 0.4 + shakeY, cameraZ],
        rotation: [0, 0, tiltZ],
        fov: 48,
      }}
    >
      <color attach="background" args={['#060912']} />
      <fog attach="fog" args={['#060912', 4.5, 17]} />

      <ambientLight intensity={0.45} />
      <spotLight position={[0, 8, 5]} angle={0.55} penumbra={0.85} intensity={4.2} color={accentColor} />
      <pointLight position={[-4, 1, 3]} intensity={1.8} color="#3B82F6" />

      <gridHelper args={[32, 32, accentColor, '#1E293B']} position={[0, -2.6, 0]} />

      {/* 3D Architectural Pillars */}
      {[-3.8, 3.8, -6.2, 6.2].map((xPos, idx) => (
        <mesh
          key={`${beatIndex}-${idx}`}
          position={[xPos, Math.sin(frame / 28 + idx) * 0.25, -2.8 - idx * 1.6]}
          rotation={[0, beatIndex * 0.22 + frame * 0.004 * (idx % 2 === 0 ? 1 : -1), 0]}
        >
          <boxGeometry args={[0.85, 6.5, 0.85]} />
          <meshStandardMaterial color="#0F172A" metalness={0.75} roughness={0.22} />
        </mesh>
      ))}
    </ThreeCanvas>
  );
};
```

---

## PART 4: ONE-CLICK LAUNCH PROMPT FOR CLAUDE CODE (100% ENGLISH)
Copy and paste this exact prompt into Claude Code and pick a topic number:

```text
Read CLAUDE.md carefully. Produce a complete viral YouTube Short (1080x1920, 30fps) in 100% native American English using our Ricks-Clips pacing (Engine A "YOU" Loophole or Engine B "Action Triple-Twist").

SELECTED_TOPIC = 1
(1) "The Secret Loophole That Lets Swiss Banks Hide Billions Legally" (Engine A - "YOU" Paradox & Loophole)
(2) "How Fake Gold Mines Tricked Millionaires in the 1800s" (Engine B - Action Triple-Twist)
(3) "Why Luxury Brands Burn Millions of Dollars of Unsold Bags Every Year" (Engine A - Paradox & Hidden Window)
(4) "How a Cardboard Army Fooled Spy Planes in World War 2" (Engine B - Deception Triple-Twist)
(5) "The Tiny Loophole That Lets Airlines Overbook Your Seat Legally" (Engine A - "YOU" Immersion & Twist)

Execute ALL steps autonomously right now:
1. Write a 4-second-per-beat American English script in `src/data/beats.json` with a cold-open hook, alive character emotions/gestures, 3D camera cuts, and a seamless loop.
2. Generate the free American English voiceover (`public/voiceover.mp3`) and exact word timestamps (`public/captions.json`) via `python scripts/generate_voice.py`.
3. Generate procedural SFX (`boom.wav`, `whoosh.wav`, `cash_slide.wav`, `bgm.wav`) via `python scripts/generate_sfx.py`.
4. Build `src/Composition.tsx` combining `Scene3D.tsx`, `HeroCharacter.tsx` (our stylish suited & glasses hero with lip-sync, blinking, and gestures), and `KineticCaptions.tsx`.
5. Render the final video to `out/viral_short_en.mp4` and show me the exact output path when finished.
```
