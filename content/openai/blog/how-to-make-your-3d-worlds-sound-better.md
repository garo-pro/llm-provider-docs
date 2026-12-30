# How to make your 3D worlds sound better

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

In ChatGPT and Codex, you can now generate and layer realistic sound effects, ambience, dialogue, and instrumental music for your 3D worlds.

When you describe a scene to [GPT-6.3 Astra](/codex/whats-new/gpt-63-astra), it can write a prompt for each sound. Astra sends those prompts to a new [audio model](https://deploymentsafety.openai.com/sound) that generates the clips in high-fidelity stereo.

With audio understanding, Astra can listen to each clip and refine its prompt based on what it hears. It can then ask the audio model for another take, listen again, and check whether the new take is closer to what you had in mind.

To get started, describe what you want to hear and how it should change as you move through the world.

## Weightless

I’ve always wanted to explore the International Space Station. And I’ve always wondered what it would feel like to be weightless. So I recreated the ISS with Codex and GPT-6.3 Astra.

What I love about 3D sound in microgravity is how much a single sound can tell you about the way you’re moving.

Put on your headphones and press play. As you drift past a pump, listen to its hum fade behind you.



[A 46-second tour of the International Space Station in Weightless, from the Cupola overlooking Earth to the Kibo laboratory.](https://cdn.openai.com/devhub/blog/introducing-sound/weightless-drift-1080p60-579adc8ddca46aae.mp4)



To recreate the station, Astra used audio and video understanding to study technical drawings, footage from astronaut tours, and audio recordings from aboard the ISS.

We went pretty far with binaural audio. Astra built a custom WebAssembly renderer that runs inside an `AudioWorklet`, part of the browser’s [Web Audio API](https://www.w3.org/TR/webaudio/). The renderer uses measured head-related transfer functions (HRTFs) to simulate how sound reaches each of your ears from different directions and distances.

As you float through the station, the engine continuously recalculates how sounds travel through open hatches, around equipment racks, and off the walls. Even the seven windows of the Cupola have their own reflections.

**Try this prompt with Astra**



**Prompt:**

```text
Build a first-person, freely explorable International Space Station experience that can run in my browser. Use WebGPU and the Web Audio API. Push the realism of direct, per-source binaural rendering as far as you can.

Let me push off a handrail and drift through a hatch. As I pass a pump, I should hear its hum fade behind me.

Have Astrobee fly overhead and disappear behind an equipment rack. Let me hear its fans speed up as it turns. I should be able to tell where it’ll reappear just by listening.
```

**Astra’s audio prompts**



**Mechanical timer:**

```text
A mechanical stopwatch ticks alone very close to a studio microphone. Crisp, articulate tiny metal clockwork tick-tock at two equally spaced ticks per second with a faint wound spring escapement, alternating in pitch, very regular all the way through. The same sound from first sample to last, seamless looping. Pure isolated dry mono foley, silence in between ticks. No alarm, no room, no background noise, no voice, no music.
```



**Coolant pump:**

```text
Single small spacecraft coolant circulation pump running continuously at a fixed load, low smoothly pulsing rotor vibration, very audible stable low fundamental with fine overtones and a slight watery bearing buzz. Close microphone on the motor housing in a silent dead room. Real utilitarian machinery, dry mono, constant and already running from first sample to last for looping. No clicks, no voice, no music.
```



**Astrobee:**

```text
Loud, clear, close-up recording of a little electric drone motor whirring continuously. Steady pitched buzzing fan with distinct high speed propeller whine and wind, stable speed. Microphone right beside the motor. Dry isolated mono noise, no environmental ambience, no music.
```

**What we got**

One of my favorite details is Astrobee, the little robot that flies overhead around 0:43. You can still hear where it’s going after it leaves the frame.

The first recording of Astrobee’s motor was almost silent. Astra asked for another take, this time specifying a “loud, clear, close-up recording” with the microphone right beside the motor.

Astra cut a five-second loop from that second recording and attached a copy to each of Astrobee’s two fans. As the robot adjusts its thrust, the pitch and volume of each fan change independently.

[Explore Weightless in your browser.](https://weightless.openai.chatgpt.site/)


## Afterlight

With Astra, [Thomas Ricouard](https://x.com/Dimillian) created [an immersive 3D world](/blog/building-afterlight-with-astra) called [Afterlight](https://afterlight-piscine-des-ormes.openai.chatgpt.site/). It runs a custom spatial audio engine built entirely on the Web Audio API.

The engine uses convolution reverb to recreate the acoustics of each room. In Bassin 2, you can hear how big the room is from the echo of a single splash. As your ears dip below the surface, the echoes give way to a low rumble and the sound of bubbles. When you surface, the whole room comes rushing back.

Astra wrote the code that times the splashes to a swimmer’s strokes. In another scene, it synced an orchestral score with a simulated change in gravity. The browser mixes everything in real time.

Thomas shared two examples of how Astra turned his description of a scene into a prompt for each sound.

### L’Apesanteur

Pay attention to the orchestra just before the water falls back into the pool.



[Water rises out of a pool overlooking Earth, hangs in the air, and splashes back down.](https://cdn.openai.com/devhub/blog/introducing-sound/afterlight-pool-4a547fe0650c7aef.mp4)



**What Thomas asked Astra**



**Prompt:**

```text
It should be very relaxing, harmonious, beautiful space opera music, but gravity should still feel daunting. We need to hear the water as the bubbles emerge.
```

**Astra’s audio prompts**



**Music:**

```text
Original instrumental orchestral space opera, incredibly serene and beautiful. Wide stereo, clean cinematic recording, deep gravity.
```



**Rising water:**

```text
A massive volume of water is drawn slowly upward from a pool into a sphere. Very low smooth wet suction, slowly rising glissando of liquid stretching and pulling away, thousands of small sticky droplets pattering upward and a low creak of huge pressure building.
```



**Falling water:**

```text
A gigantic heavy slab of water drops directly into an indoor swimming pool, one devastating bass impact followed immediately by a stadium-sized splash, hollow reverberant roll and heavy droplets raining back down and dissipating.
```

**What we got**

Astra listened to the 96-second orchestral score and found a natural break near the end. It synced that break with the gravity simulation in Afterlight. As the water hangs in the air, the orchestra holds its notes. Around 0:17, just before the water crashes back into the pool, everything goes almost silent.

[Watch the water rise in L’Apesanteur.](https://afterlight-piscine-des-ormes.openai.chatgpt.site/?start=apesanteur)


### Bassin 2

Listen carefully to the underwater transition.



[A swimmer moves above and below the surface of the pool in Afterlight.](https://cdn.openai.com/devhub/blog/introducing-sound/afterlight-diving-ae055354bb067185.mp4)



**What Thomas asked Astra**



**Prompt:**

```text
Bassin 2 is pristine and open. I want to hear the crystal-clear water moving slowly against the tiles, the inflatable toys bumping into each other, and the distant sounds of a functioning municipal swimming pool.

It should feel alive even though nobody is there. Add public address announcements, but make some of them feel slightly broken. Sometimes there's a voice, most of the time there's just the signal and nobody speaks.

This is also where we need to make swimming feel incredible. Every stroke, every splash, the transition underwater and the sensation of coming back up for air.
```

**Astra’s audio prompts**



**Ambience:**

```text
Quiet location sound alone in an enormous pristine empty sunlit indoor swimming hall on a summer morning. Long, bright, very wide cathedral-like tiled echoes of the lazy, gentle lapping of a perfectly clean pool from 10 metres away, the occasional soft distant water slap followed by a long sparkling decay in the still air. Serene and strangely empty, natural.
```



**Diving:**

```text
The listener's ears go BELOW the surface of a swimming pool. Sharp close watery gulp, plunging into a very deep muffled underwater wash with a tumbling cloud of little bubbles rolling past the ears, fading quickly into the deep silence.
```

**What we got**

Astra used separate recordings for swimming at the surface and underwater. The engine tracks the position of your ears relative to the waterline. Over just eight centimeters, it crossfades between the recordings while a low-pass filter muffles the sounds of the room.

The rush of bubbles as you go under and the splash as you come up for air each have their own recording.

[Dive into Bassin 2.](https://afterlight-piscine-des-ormes.openai.chatgpt.site/?start=basin2)


## Razorline

In Razorline, which [Justin Ankrom](https://x.com/jankrom123) built with GPT-6.3 Astra, you fly through different landscapes in a wingsuit.

Justin wanted you to feel the nerves before you jump, the rush of skimming the treetops, the panic when you fly into a storm, and the relief when you make it through.

### Holding your breath under a rock arch

Listen for rain on the pilot’s visor, then a crack of thunder. As the arch comes into view around 0:37, listen to his breathing.



[A wingsuit pilot jumps from a snowy cliff in Razorline, flies through a storm in the Alps, and clears a rock arch above a sunlit lake.](https://cdn.openai.com/devhub/blog/introducing-sound/razorline-carve-00117b83195d9a25.mp4)



**What Justin asked Astra**



**Prompt:**

```text
I really want to hear him starting to panic as he approaches the hole in the rain and then that sense of relief when he comes out into the sunlight.
```

**Astra’s audio prompts**

Astra asked for a second of silence between the rain and the thunder so it could split the recording and loop just the rain. It kept the pilot’s breathing separate so he could hold his breath until you cleared the arch.



**Rain hitting the helmet:**

```text
Steady hard rain pelting a polycarbonate helmet visor in a sudden alpine cloudburst. Recorded up close from inside the helmet.
```



**Thunder across the valley:**

```text
A single sharp distant thunderclap, a very clear sudden and loud atmospheric dry crack at the beginning, followed by an impressively deep bass rumble that rolls and echoes irregularly across a wide mountain valley for several seconds, naturally decaying away.
```



**The pilot starting to panic:**

```text
A sharp gasp of fear, then three ragged accelerating pairs of fast panting breaths with a low voiced tone, fighting panic.
```



**The last breath before the arch:**

```text
A final sharp double intake of breath. He audibly seizes up and holds it.
```



**The first breaths in the sunlight:**

```text
A quieter breath out with a natural stutter in the middle and a brief nasal inhale. No voice.
```

**What we got**

On the Carve map, lightning flashes over the Alps. Half a second later, the wind and rain dip so you can hear the crack of thunder. As the rock fills the screen, the pilot takes two quick gulps of air. You can still hear the wind, but he holds his breath until you clear the arch.

In the first version, the pilot let out a long sigh when he reached the sunlight. Justin told Astra, “The sigh at the end feels a little bit out of place.” Astra replaced it with two small breaths. You hear him start breathing again while he’s still flying at full speed.

[Fly through the Alps in Razorline.](https://razorline.openai.chatgpt.site/)


---

Ok, now it’s your turn. I can’t wait to see (and hear!) what you’ll build.