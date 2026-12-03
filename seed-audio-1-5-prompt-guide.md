# Seed Audio 1.5 prompt guide

This guide explains how to write prompts for Seed Audio 1.5 audio generation and audio track separation.

* For audio generation, describe the desired audio directly, write an audio script that sequences and coordinates sounds, or add a timeline when exact timing matters.

* For audio track separation, specify the number of output tracks, the sounds to retain in each track, and the boundaries between targets.

**Get started with Skills**

|Skill |Function |Suitable tasks |
|---|---|---|
|`seed-audio-1-5-pe` |Optimizes prompts according to the prompt guidelines without calling APIs. If you are unsure how to write audio prompts, have dialogue without performance directions, or have an unstructured draft, provide the original text. The Skill preserves the dialogue and explicit requirements while adding actionable descriptions of performance, music, ambience, sound effects, and timing. |Text\-to\-audio, multimodal reference\-to\-audio, and audio track separation |

1. Run the following command to install the Skill.

   ```bash
   npx --yes skills@latest add "https://arkdocs-en.tos-ap-southeast-1.volces.com/skills/" \
     --skill seed-audio-1-5-pe \
     --yes
   ```

2. Enter the following in the Agent dialog box to start refining your prompt.

   ```text
   Use the seed-audio-1-5-pe Skill to optimize the following prompt. Optimize the text only; do not generate audio:
   <Your prompt>
   ```

## Audio generation

### Prompt detail levels

Choose a level based on the amount of control your scenario requires.

|Prompt type |Complexity |When to use |Suitable scenarios |
|---|---|---|---|
|1. **Simple description** |Low |The request only needs to describe the desired audio and its main characteristics. |Short voice\-overs and simple background or ambient audio |
|2. **Audio script** |Medium to high |You need to control how the audio develops, the order of events, and how elements interact. |Monologues, audiobooks, instructional narration, and similar content |
|3. **Timeline\-based audio script** |Medium |You need to specify when each sound starts, how long it lasts, or when sounds overlap. |Fine\-grained control of generated results |

#### Simple description

* **Recommended structure**: `Audio subject` + `Auditory characteristics` + `Required constraints`

* **Audio subject**: Speech, ambience, sound effects, or another audio element.

**Text\-to\-audio examples**

|Scenario |Prompt |Output |
|---|---|---|
|Single\-speaker voice\-over |```text```<br>```[Recording Constraints] Generate only this speaker as dry, close-miked speech. Do not include music, sound effects, ambient noise, room reverb, a second speaker, or silence at the beginning or end. Allow only natural breaths between sentences. Do not leave long pauses.```<br>```A young adult female voice, soft and youthful with a breathy quality, speaking at a steady pace in a calm, natural tone. Deliver the following continuously: "I have told you before, this is not how we handle things around here. Let me finish what I have to say, and then you can decide for yourself. There is really no need to rush any of this."```<br> |[Single-speaker voice-over output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/14430828182222420522.wav)<br> |
|Multiple\-speaker voice\-over |```text```<br>```A young adult English woman with a clear, bright voice and a natural British accent speaks quickly, full of genuine frustration that turns into helpless laughter.```<br>```A young adult English man with a warm, textured baritone and a distinct British accent speaks with animated concern and fond, restrained humour.```<br>```Woman (exasperated, breathless): "I cannot believe I let you talk me into this. My hands are frozen, my hair is ruined, and I think my umbrella has given up."```<br>```Man (apologetic but smiling): "I said it might rain. I did not say the sky would take it personally."```<br>```Woman (trying to stay annoyed, then laughing): "This is not rain. This is a full betrayal."```<br>```Man (softening, earnest): "All right, I am sorry. I should have brought you somewhere warm."```<br>```Woman (surprised, quieter): "You mean that?"```<br>```Man (gentle, teasing): "Aye. Though I still think you look brilliant."```<br>```Woman (flustered, smiling): "That is a terrible apology."```<br>```Man (warmly): "But it worked a little."```<br> |[Multiple-speaker voice-over output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/8790302292557516125.wav)<br> |
|Single sound effect: metal impact |```text```<br>```A heavy metal pipe falls onto a metal surface, a dull, low-pitched, weighty impact with a dense metallic thud. The sound is close and clear against a quiet background. No speech or music.```<br> |[Metal impact sound effect output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/11342077221220961923.wav)<br> |
|Sound design: magical energy |```text```<br>```A magical circle opens and sustains a deep, steady arcane hum with a gentle pulsing energy. Soft crystalline shimmers rise around it with spacious reverb. No speech or music.```<br> |[Magical energy sound effect output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/11791316120232258574.wav)<br> |
|Mixed audio: cafe ambience |```text```<br>```Inside a warm, intimate cafe, soft jazz piano plays quietly in the background, accompanied by indistinct distant conversation, occasional light clinks of porcelain cups, and the steam of an espresso machine. Close-miked. The sound is natural and layered in depth, with no intelligible dialogue and an overall relaxed, comfortable feel.```<br> |[Cafe ambience output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/01e00c3aa527474f9327e9d494b83445_758f6f1e71d1407ab6222048ce923aa3.wav)<br> |

**Reference\-audio\-to\-audio example**

|Scenario |Reference audio and prompt |Output |
|---|---|---|
|Castilian Spanish presenter |**Reference audio**<br><br>[Castilian Spanish presenter reference audio](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/ES-ES_Society_L1_005_01.wav)<br><br><br> <br><br>**Prompt**<br><br>```text```<br>```Indoor office setting, with close-miked speech and no noticeable reverb. The speaker (a young adult male with a deep, steady voice, Castilian Spanish accent, a content creator or presenter, @Audio 1) addresses the camera at a steady, moderate pace in an even tone: "Las leyes contra la sodomía o leyes 'buggery' son de hace quinientos años, pero hoy protagonizan una polémica judicial en Londres."```<br> |[Castilian Spanish presenter output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/0062_ES-ES_Society_L1_005.wav)<br> |

#### Audio script

* **Recommended structure**: `Opening audio and setting` + `Sequential speech, sound effects, and music` + `Transitions and changes between sounds` + `Ending`

* **Key point**: Describe the timing and interplay of sounds. State whether music and sound effects are continuous or brief.

* **Prompt template**:

> In a [use case or style] and [setting], first hear [opening sound], followed by [a new sound or line of dialogue]. When [a line, action, or sound] occurs, [another sound] enters simultaneously and [builds, fades, approaches, or recedes]. End with [how speech, music, and ambience resolve].

**Text\-to\-audio examples**

|Scenario |Prompt |Output |
|---|---|---|
|Ambient sound effects: distant to near |```text```<br>```Ambient sound and sound effects only. A narrow alley at night under steady, fine rain. First, footsteps splash through puddles in the distance, gradually drawing closer, each step producing a light splash. Then, keys gently clink nearby, followed by the sound of a key entering the lock and turning. A wooden door creaks open and the footsteps move indoors. Once the door closes, the outdoor rain becomes muffled, leaving only the nearby sound of water dripping from clothes before gradually fading into silence. No speech or music.```<br> |[Distant-to-near ambience output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/f04e85ece45e43a88b3958d40960f54c_fbfe9eff6bd24115bfea46461982cb7d.wav)<br> |
|Background music: gradually building layers |```text```<br>```Instrumental music only. A warm, soothing piece begins with solo piano, introducing the melody through sparse, gentle notes. Soft sustained strings gradually enter beneath the piano. In the middle section, light percussion joins, making the rhythm clearer and the melody more open and bright. Near the end, the percussion drops out first, the strings gradually soften, and the piano resolves on a stable chord, allowing the resonance to fade naturally. No speech. Duration: 15 seconds.```<br> |[Layered background music output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/66988cded5cb4cd4a6037f787f325396_0e144f33d2fa45bd95f066ae923b3790.wav)<br> |
|Music generation |```text```<br>```Genre: Modern Lo-fi Hip-Hop, chill boom-bap beat, 92 BPM, 4/4. Vocal: Male rap, smooth mid-tone flow, natural pronunciation, not aggressive. Light ad-libs, subtle backing vocal hooks. Instrument: Warm sampled piano loop, soft kick and snare, gentle vinyl crackle, low muted bassline, minimal synth pad. Mood: Calm, reflective, hopeful, late-night vibe. No loud drops. Structure: Intro (4 bars) -> Verse 1 -> Hook -> Verse 2 -> Hook -> Bridge -> Hook -> Outro (4 bars fade out).```<br>```Lyrics: [Intro] Yeah Look Uh. [Verse 1] Woke up to the sound of the city glow / Got a whole lot of dreams that I still gotta grow / Days moving fast but I take it slow / Keep my head up even when the wind blow / I seen the lows, I seen the empty road / Carry all my weight but I won't let it show / No need for the rush, no need for the show / Just stay true to the person that I already know. [Hook] We ride through the night, follow the light / Every wrong turn teaches me to fight / Keep my mind right, keep my vision bright / One step at a time, gonna make it right. [Verse 2] People talk noise, but I block the sound / Focus on the path where my passion's found / Some days feel heavy, some days unbound / Fall down, get up, stand back on the ground / Ain't chasing gold or the crowd's applause / Building up my soul, healing all the scars / Life ain't perfect, that's just how it goes / I keep pushing forward, that's the way I roll. [Bridge] Dark days don't last, but strong people do / Trust in what I got, I know my truth / No need to hurry, I'm making my move / This story's mine, I write every clue. [Outro] Yeah / One step at a time / Uh / Make it right.```<br> |[Lo-fi hip-hop song output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/One%20Step%20at%20a%20Time.wav)<br> |
|Action scene: speech, effects, and music |```text```<br>```Cinematic drama. In a vast stone hall, slow footsteps are heard first, accompanied by faint armor clinks and distant dripping water. The footsteps suddenly stop. A young woman says in a low voice, "Wait, something is coming." As soon as she finishes, a deep roar sounds in the distance, followed by heavy impacts that draw closer. Low strings enter and gradually build. Next comes the metallic scrape of a sword being drawn, and a middle-aged man urgently shouts, "Get back!" The instant his shout ends, a violent impact erupts and the music shifts into intense orchestral scoring. The impact's reverberation is mixed with falling rubble; the music then quickly fades, leaving only the characters' hurried breathing and the hall's echo before naturally dissipating.```<br> |[Action scene output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/3cbb3e9f9fb04076960a9efa52c3754b_63a1e04be86c457da7f13ba8a8f52b57.wav)<br> |

**Reference\-audio\-to\-audio examples**

|Scenario |Reference audio and prompt |Output |
|---|---|---|
|Single\-speaker commercial voice\-over |**Reference audio**<br><br>[Coffee commercial reference voice](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/Reference_Commercial-Voice-over.wav)<br><br><br> <br><br>**Prompt**<br><br>```text```<br>```Elegant coffee commercial. A warm, refined acoustic BGM begins with soft brushed drums, mellow upright bass, and gentle jazz guitar chords, creating a calm early-morning cafe atmosphere. The music remains understated beneath the voice and naturally fades out after the final line. Woman (@Audio 1, natural American English accent, warm low-mid register, velvety and intimate tone, poised and quietly confident advertising delivery): "Some mornings deserve more than just coffee. Our small-batch roasted beans bring out a smooth, chocolatey richness in every cup, with a finish that lingers beautifully. Take a moment, brew something exceptional." The final words are delivered softly with a subtle smile as the guitar chord, bass, and brushed drums crossfade into a gentle, unhurried decay.```<br> |[Coffee commercial output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/50232a01d2f24ce6b5ba3e0aeff61062_73af3f1dc0ba4d6abeca4142f092e008.wav)<br> |
|Two\-person dialogue |**Reference audio 1**<br><br>[Emma reference voice](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/Emma%20Carter.wav)<br><br><br> <br><br>**Reference audio 2**<br><br>[Ryan reference voice](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/Ryan%20Cole.wav)<br><br><br> <br><br>**Prompt**<br><br>```text```<br>```[BGM] Low cello pulses and sparse piano notes establish a tense suspense score, continuing beneath all dialogue without covering the voices.```<br>```[SFX] A deserted parking garage at night, with continuous ventilation hum, buzzing fluorescent lights, and scattered water drips echoing against concrete.```<br>```Emma (@Audio 1, angry, sharply calling out): "Ryan! Stop!"```<br>```Ryan (@Audio 2, irritated, snapping at her): "What do you want?"```<br>```Emma (@Audio 1, accusing him directly, strong and forceful): "The USB drive. You took it from my desk."```<br>```Ryan (@Audio 2, angry denial, raised voice): "I didn't take anything!"```<br>```Emma (@Audio 1, clipped and emphatic): "You were the last person in my office."```<br>```Ryan (@Audio 2, defensive and furious): "That doesn't mean I stole your damn drive!"```<br>```[SFX] Ryan walks quickly toward his car. Hard, hurried footsteps echo across the garage. Emma follows with firmer, quicker steps. Keys rattle in Ryan's hand.```<br>```[BGM] The low cello pulses continue, growing more insistent beneath the argument.```<br>```Emma (@Audio 1, loud, commanding): "Don't walk away from me!"```<br>```Ryan (@Audio 2, angry): "Get out of my way!"```<br>```Emma (@Audio 1, confrontational): "That drive has the footage of you breaking into the safe."```<br>```Ryan (@Audio 2, shouting defensively, with fear entering his voice): "You don't know what you saw!"```<br>```Emma (@Audio 1, firm): "Then explain it!"```<br>```[SFX] Ryan opens his car door. Emma triggers her nearby car alarm, which echoes through the garage beneath their raised voices.```<br>```Ryan (@Audio 2, startled and shouting): "Turn that off!"```<br>```Emma (@Audio 1, raising her voice over the alarm): "Give me the drive!"```<br>```[SFX] A distant security door opens and shuts. A guard's footsteps begin far down the garage and grow clearer beneath the following exchange.```<br>```Ryan (@Audio 2, anger faltering): "Please, just turn it off. Someone's coming."```<br>```Emma (@Audio 1, stern): "Give it back, or explain to security why you took it."```<br>```Ryan (@Audio 2, frightened, speaking quickly): "All right! I have it. They told me to take it!"```<br>```Emma (@Audio 1, sharp): "Who told you?"```<br>```Ryan (@Audio 2, scared): "I can't tell you."```<br>```[SFX] Emma switches off the alarm. Its last echo decays. Ventilation, dripping water, and approaching footsteps remain audible. Ryan takes a shaky breath.```<br>```[BGM] The cello continues beneath the silence, joined by a tense repeating piano note.```<br>```Emma (@Audio 1, angry): "You broke into that safe for them, didn't you?"```<br>```Ryan (@Audio 2, distressed): "I didn't have a choice! They said if I got the footage back, they'd leave me alone."```<br>```Emma (@Audio 1, forceful): "Give me the drive. Now."```<br>```Ryan (@Audio 2, panicking): "Please. Let me take it. If I go back without it..."```<br>```Emma (@Audio 1, cutting him off): "Hand it over!"```<br>```[SFX] Ryan's breathing turns ragged. Fabric rustles as he places the USB drive on the metal car roof with a distinct click. Emma picks it up. The guard's footsteps continue to approach.```<br>```[BGM] The cello pulse tightens and the piano grows more dissonant.```<br>```Ryan (@Audio 2, breaking down and shouting in terror): "You think this ends with me?! They'll come looking for you!"```<br>```[SFX] Only Ryan's strained breathing and the approaching footsteps remain.```<br>```[BGM] The suspense score swells into an unresolved cello chord, deep bass pulse, and piercing piano note, then gradually fades with the garage sounds.```<br> |[Two-person dialogue output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/Two-Person%20Dialogue%20with%20Reference%20Auido.mp3)<br> |

**Video\-reference\-to\-audio examples**

|Scenario |Input assets and prompt |Output |
|---|---|---|
|Ocean liner evacuation |**Input video**<br><br>[video](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/silenced.mp4)<br><br><br> <br><br>**Prompt**<br><br>```text```<br>```Setting: A luxury ocean liner encounters a storm at night, begins to list, and initiates an emergency evacuation. Do not use added non-diegetic disaster music, modern alarms, or exaggerated disaster-film sound effects. A small string ensemble at the side rear of the dining saloon plays an elegant 1930s chamber waltz. Low guest conversation fills the room, with subtle sounds of glasses, china, silverware, tablecloths, fabric, and chairs. Wind, rain, and thunder can be heard outside the glass windows. The ship begins to vibrate slightly. Tableware trembles softly and the chandelier glass lightly clinks. A female guest asks quietly, with unease, "Did you feel that?" A male guest replies, "Yes, hold the table." The strings continue as guest conversation briefly fades. Cut to the ship at sea: storm winds, driving rain, and crashing waves. Cut back inside. A crew member speaks into the ship's intercom: "Understood." The strings try to maintain a normal tempo, but the musicians hesitate. The ship suddenly lists sharply. A violinist loses balance, the bow scrapes sideways across the strings, and the ensemble stops at once. Guests cry out. Glasses, dinner knives, plates, and trays slide in the same direction; chair legs scrape across the floor; drinks spill as people grip table edges and chair backs. A middle-aged to elderly female guest says clearly, "I can't keep my balance." A young crew member enters quickly and commands, "Everybody up! Away from the windows!" An old-fashioned public-address system follows: "Passengers in the dining saloon, proceed to the forward lounge. Follow the crew." The crowd begins to evacuate in an orderly manner. A female guest turns back toward her table and cries, "My bag!" A crew member stops her and says, "Leave it!" In the corridor and stairwell, crew commands become closer and more urgent: "Hold the rail!" "Keep left!" "Stay together!"```<br> |[video](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/9%E6%9C%8823%E6%97%A5.mp4)<br> |
|Elevator emergency with six reference voices |**Input video**<br><br>[video](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/2a1ffa60-165d-4dd3-9a8a-a28d42182a52%20%281%29.mp4)<br><br><br> <br><br>**Reference audio 1 \- emergency operator**<br><br>[Emergency operator reference voice](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/female%20operator.wav)<br><br><br> <br><br>**Reference audio 2 \- Black man**<br><br>[Black man reference voice](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/Black%20Man.wav)<br><br><br> <br><br>**Reference audio 3 \- Black woman**<br><br>[Black woman reference voice](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/black%20woman.wav)<br><br><br> <br><br>**Reference audio 4 \- White woman**<br><br>[White woman reference voice](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/White%20Woman.wav)<br><br><br> <br><br>**Reference audio 5 \- White man**<br><br>[White man reference voice](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/White%20Man.wav)<br><br><br> <br><br>**Reference audio 6 \- Older white man**<br><br>[Older White man reference voice](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/Older%20White%20man.wav)<br><br><br> <br><br>**Prompt**<br><br>```text```<br>```[SFX] The elevator suddenly jolts with a heavy metallic crash. The cabin shakes and rattles as the passengers gasp.```<br>```Female emergency operator (@Audio 1, very quiet, cold, grave, emotionally detached, almost monotone) through the smartphone speaker: "911 emergency. What's going on."```<br>```Black man (@Audio 2, urgent and worried): "We're trapped in an elevator. It stopped between floors, and the lights are failing."```<br>```Female emergency operator (@Audio 1, coldly calm and direct): "Where are you located."```<br>```[SFX] Brief phone-handling sound as the smartphone is taken from the Black man.```<br>```Black woman (@Audio 3, terrified, panicked, voice shaking): "Riverside Tower, elevator four! We're between the ninth and tenth floors!"```<br>```White woman (@Audio 4, frightened, uncertain, crying): "Are they going to get us out?"```<br>```[SFX] Several restrained knocks against the closed elevator doors.```<br>```White man (@Audio 5, agitated, frustrated, deeply worried): "Nothing's working. The doors won't open."```<br>```[BGM] A suspense score begins at exactly 20 seconds. Use sustained low cellos, a deep synthesized bass pulse, and slowly rising dissonant string harmonies. Gradually increase the tension and volume until 25 seconds.```<br>```[SFX] Brief metal handrail creak and tense breathing.```<br>```Older White man (@Audio 6, urgent but composed and authoritative): "Everyone stay away from the doors."```<br>```[SFX] The electricity flickers, followed by a sudden metallic groan and complete power failure.```<br>```[BGM] The suspense score reaches its peak. At exactly 25 seconds, stop the BGM abruptly with no fade or lingering musical tail.```<br> |[video](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/9%E6%9C%8823%E6%97%A5%20%281%29.mp4)<br> |

#### Timeline\-based audio script

Seed Audio 1.5 supports timeline control for the timing and duration of sound effects and background music and for coordinating them with dialogue.

**Suggested formats**

* **Format 1**: Use `[start time:end time]` to specify the overall duration, dialogue timing, and transitions for sound effects and music.

   ```text
   [0.0s:49.5s] Energetic, rhythmic electronic music plays throughout.
   [0.0s:1.2s] A crisp splash is heard at the opening.
   A young boy with a clear, youthful voice and an innocent manner speaks at a steady, relaxed pace, with a light, cheerful tone:
   [1.9s:4.9s] "BYD is the big ship that I saw at the pier."
   ...
   [13.4s:15.4s] The music shifts to a more intense, fast-paced, futuristic melody, interspersed with simulated camera shutter sounds.
   ```

* **Format 2**: Define a timeline for the entire audio sequence.

   ```text
   [General Requirements]
   <Purpose, overall style, target duration>. Speak only the dialogue. Do not read character names, timecodes, or instructions aloud.
   [Speakers]
   Character A: <Perceived age, vocal gender, timbre, typical speech characteristics>.
   Character B: <Perceived age, vocal gender, timbre, typical speech characteristics>.
   [Timeline]
   00:00-<End time> [Background] <Setting, continuous ambient sounds, spatial acoustics, distance, and volume>.
   00:00-<Time> [Music] <Style, mood, instruments, tempo, and how the music enters or exits>.
   <Start-end time> [Sound Effect] <Sound source, acoustic qualities, distance, and changes over time>.
   <Start-end time> Character A (<Emotion, pace, pauses, or emphasis>): "<Dialogue>"
   <Start-end time> [Pause] <Who stops speaking and which background sounds continue>.
   <Start-end time> Character B (<Emotion and delivery>): "<Dialogue>"
   <Start-end time> [Sound Effect] <Effects that overlap with or transition into or out of dialogue>.
   <Start-end time> [Music] <How the music enters, builds, changes, softens, or stops>.
   <Start-end time> [Ending] <Which sounds remain and how each audio layer concludes>.
   Add time segments as needed. Omit characters or sound categories that do not apply.
   ```

**Text\-to\-audio examples**

|Scenario |Prompt |Output |
|---|---|---|
|Three\-speaker dialogue with background music |```text```<br>```Audio Book/Audio Drama```<br>```[Speakers]```<br>```Mommy Aden: 30s female, warm, patient, soothing storyteller voice```<br>```Lily: 8 female, curious, sweet, reading carefully```<br>```Leo: 14 male, thoughtful, steady, slightly deeper voice```<br>```[Timeline]```<br>```00:00-01:17 [Background] Cozy living room, warm acoustics, extremely quiet noise floor, close-miked.```<br>```00:00-01:17 [Music] Soft, slow-tempo piano with gentle ambient strings, calm and reflective.```<br>```00:00-00:03 Mommy Aden (gentle, settling in): <soft throat clearing> Right, so...```<br>```00:03-00:33 Mommy Aden (calm, storytelling rhythm): We've kind of talked about this already. Satan, who was Lucifer in heaven, was one of the angels. And he used to sing very, very beautifully. But he wanted people to worship him. He got so proud, and because of that pride, he wanted to be like God. He even tried to take over. And what happened? God said, "Get out of here," and cast him out of heaven.```<br>```00:34-00:35 Lily (quietly absorbing): Okay.```<br>```00:36-00:44 Leo (thoughtful, steady): And you know what, Mom? The Bible actually says that pride comes before a fall. That's exactly what happened to him.```<br>```00:44-00:46 <soft paper rustling>```<br>```00:46-00:51 Lily (reading, slightly hesitant): So, this next question is for you, Mommy Aden.```<br>```00:52-00:53 Mommy Aden (warm, encouraging): Okay.```<br>```00:54-00:56 Lily (careful pronunciation): It's from... Tefi?```<br>```00:57-01:03 Lily (curious): Did God create demons? If so, why?```<br>```01:04-01:13 Mommy Aden (deliberate, tender): Hmm. God did not create demons, sweetie. <soft breath> God created angels.```<br> |[Three-speaker timeline output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/PE_T2A_BAD_0103.wav)<br> |
|Single\-speaker voice\-over with pauses and emotional shifts |```text```<br>```[Speakers]```<br>```Mara: 30 years old, female, low smoky alto, intimate and breathy, slightly husky texture, restrained delivery that gradually shifts from calm recollection to quiet fear.```<br>```[Timeline]```<br>```00:00-00:24 [Background] An abandoned coastal lighthouse at night. Distant waves break below the cliffs. Soft wind moves through a cracked window. The voice is close-miked with subtle natural reverb and an extremely quiet noise floor.```<br>```00:00-00:24 [Music] Sparse low cello drones with faint glass harmonics. The music is tense and atmospheric, slowly increasing in intensity while remaining quiet and unobtrusive.```<br>```00:00-00:04 Mara (quiet, reflective, breathy voice, very slow pacing): "I used to think the lighthouse was warning ships away from the rocks."```<br>```00:04-00:07 Mara (faintly amused, nostalgic): "That was the story Dad told me."```<br>```00:07-00:12 Mara (slower, more intimate): "But every night, just before midnight, the light turned toward our house."```<br>```00:12-00:14 Mara (silent pause, holding back unease):```<br>```00:14-00:18 Mara (uneasy, slightly trembling): "I never told anyone what I saw in the window."```<br>```00:18-00:21 Mara (shaken, whispering): "It looked exactly like me."```<br>```00:21-00:23 Mara (silent pause, growing fear):```<br>```00:23-00:24 Mara (quietly terrified): "And tonight... it waved back."```<br> |[Single-speaker timeline output](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/seed-audio-prompt-guide/4277984009834854945.wav)<br> |

### Prompt element techniques

#### Character voice design

* **Recommended structure**: `Perceived age and vocal gender` + `Vocal register` + `Vocal texture` + `Distinctive traits` + `Emotional state` + `Speaking pace`

* **Key point**: Specify who is speaking, the defining qualities of the voice, and the emotion and pace of delivery.

* **Prompt template**:

> A [perceived age and voice gender] voice in a [vocal register], with a [vocal texture] tone and [distinctive vocal traits]. Convey [emotional state or progression], speaking at [pace and pause pattern]. Dialogue: "[content]"

|Aspect |Terms and phrases |
|---|---|
|Age and vocal gender |child's voice; young adult voice; middle\-aged voice; elderly voice; male voice; female voice; androgynous voice |
|Vocal register |deep, low\-pitched; mid\-to\-low pitched; mid\-range voice; mid\-to\-high pitched; high pitched; piercing |
|Vocal texture |deep and full\-bodied; resonant; rich; light; smooth; slightly husky; raspy; gritty |
|Distinctive vocal traits |breathy; slightly nasal; light vocal fry; a subtle vocal tremor; crisp articulation; relaxed articulation |
|Emotional expression |calm; gentle; curious; hesitant; delighted; sad; tense; angry; resolute; restrained; offhand |
|Speaking pace |slow; unhurried; normal pace; slightly brisk; hurried; natural pauses; gradually speeding up; slowing at sentence endings |
|Rhythm and pauses |steady and even; natural pauses; halting; fluid and tightly paced |
|Local pace changes |gradually speed up; gradually slow down; slow down for key lines; slow down at sentence endings |

**Character examples**

* **Composed male narrator for audiobooks**: 30s\-40s, grounded baritone, warm textured, calm and immersive, slow measured pace.

* **Villain or demonic cultivator**: low and hoarse, slightly gritty, cold and mocking, restrained hostility.

* **Soothing narrator for advertisements or morning content**: mid\-20s, fresh clean warm tone, reassuring, moderate steady pace.

* **Cool, reserved female lead**: cold crisp tone, low and breathy, restrained emotion.

* **Gentle mentor or meditation guide**: slow grounded pace, soft and warm, sincere and peaceful.

> **Note**

* > Avoid vague terms such as *pleasant* or *sophisticated*. They do not provide useful guidance to the model.

* > Always specify age range, vocal weight, emotion, and speaking pace.

* > Always add emotion or delivery tags to dramatic dialogue: *tense* / *weary* / *mocking* / *breathless* / *steady*.

#### Dialogue and nonverbal vocalizations

* **Recommended structure**: `Exact dialogue` + `Vocal actions and timing` + `Content to be read aloud`

* **Key point**: Specify the spoken content and vocal actions such as sighs, chuckles, and breaths. Clearly distinguish dialogue from performance directions.

|Aspect |Terms and phrases |
|---|---|
|Dialogue |says, "..."; asks, "..."; narration: "..." |
|Breathing |a soft inhale; a slow exhale; a deep breath; rapid panting |
|Laughter |a soft chuckle; an involuntary laugh; hearty laughter |
|Sadness and sighs |a soft sigh; sobbing; muffled crying |
|Other vocal actions |soft throat clearing; a gasp of surprise; a grunt of effort; a muffled groan of pain |
|Timing |before speaking; during speech; during a pause; after the line |
|Reading scope |speak only the quoted dialogue; read both narration and dialogue; do not read speaker labels or directions aloud |

> **Note**

* > For a simple voice\-over, specify only the voice qualities, delivery, and dialogue.

* > For more detailed performances, add emphasis, emotional shifts, and vocal actions.

* > In scenes with multiple speakers, define each character's voice first, then add delivery instructions for each line.

#### Ambience and sound effects

Scene descriptions shape immersion, which distinguishes Seed Audio from conventional text\-to\-speech.

* **Recommended structure**: `Setting and acoustics` + `Sound source and action` + `Sound texture` + `Distance and volume` + `Timing and changes`

* For continuous background sound, focus on the environment and how the sound persists.

* For specific sound effects, focus on the action and trigger timing.

* You do not need to include every element in every description.

|Aspect |Terms and phrases |
|---|---|
|Setting and acoustics |a small enclosed room; an open outdoor space; a vast hall; subtle reverb; long reverberation |
|Sound source and action |steady rain; distant traffic; crowd murmur; approaching footsteps; clothing rustle; metallic clinks; paper rustling |
|Sound texture |crisp; dull; sharp; soft; heavy and resonant; faint and scattered; gritty |
|Distance and volume |close and clear; distant and indistinct; faint; prominent; muffled through a wall; approaching from a distance |
|Timing and changes |throughout the scene; occasional; two consecutive sounds; during speech; immediately after the line; gradually intensifying; slowly fading out |

|Sound category |Description focus |Terms and phrases |
|---|---|---|
|Ambience |Continuous or recurring background sounds that establish the setting, atmosphere, and distance. |quiet room tone; soft wind ambience; steady rainfall; indistinct crowd murmur; distant street traffic; sparse bird calls; distant rumbling thunder; distant ocean waves |
|Action and event sound effects, including Foley |Sounds produced by specific actions or events. Specify texture, timing, and change. |soft footsteps crunching through snow; subtle clothing rustle; water droplets hitting the floor; two light metallic clinks; a sudden crackle as a log is added to the fire; gentle paper rustling; the sound of a lock turning |

> **Note**

* > Choose background sounds and event effects to suit the scene. Specify their timing and relative volume.

* > Limit each scene to 3\-5 sound effects to avoid clutter. Include at least one ambient sound and two action or event effects. For combat or dramatic scenes, add atmosphere with echo / tense air / spiritual hum.

#### Background music

* **Recommended structure**: `Purpose and style` + `Mood` + `Instruments and arrangement` + `Tempo and rhythm` + `Entry and development` + `Volume balance and ending`

|Aspect |Terms and phrases |
|---|---|
|Purpose and style |dialogue underscore; opening theme; cinematic orchestral; acoustic folk; light jazz; ambient electronic |
|Mood |warm and soothing; light and upbeat; melancholic and nostalgic; mysterious and unsettling; grand and triumphant |
|Instruments and arrangement |piano lead; a string bed; brass accents; light percussion; sustained synth pads; instrumental only |
|Tempo and rhythm |slow; moderate; fast; a steady pulse; free rhythm; around 72 BPM; 4/4 time |
|Entry and development |enter at the opening; enter after the dialogue; build in layers; gradually swell; rise to a climax |
|Volume balance and ending |below the voice; a soft underscore; soften during dialogue; stop abruptly; resolve naturally; slowly fade out |

**Scenario examples**

* **Suspense audiobooks**: low strings + faint wooden flute, slow and suspenseful.

* **Morning advertisements or soothing content**: warm acoustic guitar, bright, clean, relaxing, soft lo\-fi tone.

* **Cultivation fantasy or combat**: deep cinematic strings + sparse drum hits, rising tension, dramatic.

* **Game taverns or relaxed scenes**: lively fiddle and light percussion, warm casual tavern vibe.

* **Meditation or education**: minimal airy pad, slow, calm, spacious, no heavy rhythm.

> **Note**

* > All drama and advertising prompts must specify that the music be kept at a low volume and remain secondary to the spoken voice, ensuring that all speech remains clear and prominent.

* > Avoid strong drumbeats for narration\-only content.

* > For 15\-second ads, use a single instrument rather than a complex arrangement.

* > BGM supports instrumental music only.

#### Multiple speakers and separate audio tracks

**Recommended approach**

* **Describe requested track**: List all the audio elements that need to be separated into individual tracks, such as each *speaker's dialogue*, *sound effects*, *background music*, or the *complete mixed audio*.

* **Assign a file name to each track**: For example, you can name the outputs `mixed`, `dialogue_mara`, `dialogue_john`, `sfx`, and `bgm`. You can customize the names to match the speakers and audio elements in your project.

## Audio track separation

Audio track separation extracts target sounds from a mixed audio clip according to your prompt. A precise prompt helps reduce missing audio, speaker misassignment, and leakage between tracks.

### General rules (apply to all requests)

#### Split long audio into short clips

Audio track separation supports reference audio up to 6 minutes long. For better separation results, split longer audio into 45–60\-second clips and process them individually.

#### Never use visual cues or video\-only context

Describe targets using only information that can be heard in the input audio.

* Do not reference clothing, colors, physical appearance, screen position, or silent on\-screen characters, such as "the man in the blue shirt," "the woman on the left," or "extract all 4 characters in this video" when only 2 characters actually speak.

* Reference audible traits such as gender, age group, vocal pitch or timbre, spoken lines, or acoustic properties.

* **Not recommended**: `"Extract the speech of the man in the blue suit."`

* **Recommended**: `"Extract the deep-voiced middle-aged man's speech in one track."`

#### Be explicit about track count and boundaries ("One target = one track")

Always state clearly how many tracks you want and what belongs in each track.

* Broad targets such as "all voices" or "all sound effects" are merged into a single track unless you explicitly ask to split them.

* Numbering your requested tracks, such as `①... ②... ③...` or `Track 1..., Track 2...`, eliminates ambiguity.

**Example: 3\-way broad split**

> "Please export 3 tracks: Track 1 for the vocal monologue, Track 2 for the BGM, and Track 3 for all sound effects."

**Example: 7\-track fine\-grained split**

> "Please split the audio into the following tracks: ① Senior brother's lines (including panting/coughing); ② Junior sister's lines; ③ Rain sound in one track; ④ Sword metallic slashing/clashing sound in one track; ⑤ Horse neighing and hoofbeats in one track; ⑥ Footsteps in one track; ⑦ Background music in one track."

#### Define tracks positively (by what to keep, not just what to exclude)

Always name the positive target you want in each stem. You may add negative exclusions for clarity, such as "only the male voice, no BGM or sound effects," but never define a track solely by what you want removed.

* **Not recommended**: `"Give me the audio without the background music and rain."` This is ambiguous because it does not specify whether to retain only speech or speech and other sound effects.

* **Recommended**: `"Put the young man's lines in a single track; do not keep the background music or transition sound effects."`

### Vocal and speech extraction

#### Simple scenes (1\-2 speakers, or distinct genders or age groups)

When the scene has only one speaker or a few speakers with clearly different acoustic profiles, such as one male and one female or an adult man and a young child, simple gender or age\-group prompts work reliably.

* **Male versus female dialogue split**

   * **Recommended prompt**: `"Separate the two arguing people: one track for the female voice, one track for the male voice; if there is background music, put it in a separate track. Otherwise, do not add a music track."`

* **Adult versus child split**

   * **Recommended prompt**: `"Export the adult male's voice in one track, the child's voice in one track, and the background music in one track."`

* **Grouping multiple same\-gender speakers into one track**

   * If a clip has multiple male characters and one female character, and you do not need the men separated from each other, grouping by gender is highly reliable.

   * **Recommended prompt (3 male characters and 1 mother)** : `"Put all male voices into one track, and the female voice into one track."`

#### Complex scenes (3 or more speakers, same\-gender speakers, or cartoon or pitch\-shifted voices)

When multiple speakers share the same gender or similar pitch, such as 4 men in a police drama, 2 young women conversing, or animated characters, avoid relying solely on age brackets such as `"young man"` versus `"middle-aged man"` or on character roles.

**Best practice (gold standard): Quote the target speaker's lines**

The same speaker may be identified as different speakers when their emotion, volume, or recording channel changes. Different speakers with similar pitch or timbre may also be mistaken for the same speaker. Quoting exact dialogue helps identify the target.

Provide all lines spoken by the target speaker, or quote at least 1–2 distinctive verbatim sentences. If speakers alternate rapidly or have very similar voices, provide 2–3 lines spoken by the target speaker at different points in the clip.

> When extracting a specific speaker from long audio, you must provide all of that speaker's lines. Otherwise, other sound sources may leak into the track. The approach above using a few lines does not replace this requirement.

* **Example: Animated or non\-human characters with unusual pitch**

   * **Not recommended**: `"Put the young man in Track 1 and the middle-aged man in Track 2."` Cartoon voice acting makes age labels unreliable.

   * **Recommended**: `"Put the character who said 'Oh, yes. I like that' into one vocal track, and the other character into a second vocal track."`

* **Tip for rapid arguments between similar\-sounding speakers**

   * When two older male characters with similarly raspy and loud voices shout back\-to\-back (`"你给我闭嘴！"` immediately followed by `"住嘴！"`), quoting only the first short line may not distinguish them clearly.

   * Provide 2\-3 sentences from different parts of the clip for the target speaker:

> `"Extract all lines of the speaker who said '你给我闭嘴！', '他根本就不是您孙子！', and '亲子鉴定报告我都做了！' into one track."`

#### Specify the target speaker line by line

If you need only one speaker's dialogue, list the exact target lines individually and explicitly request that only those lines be retained. "Put all vocals and speech in the same track" merges all speakers' voices and does not express the intent to extract a specific speaker.

* **Example: Quote all target utterances**

   **Input audio**

   [Input audio for target-utterance extraction](https://arkdocs-en.tos-ap-southeast-1.volces.com/files/audio/seed-audio-prompt-guide/case36-split-input.mp3)

   **Not recommended prompt**

   ```text
   Please split this audio into 1 track: ① Track 1: All vocals and speech in one track
   ```

   **Output**

   [Output from the broad vocal-extraction prompt](https://arkdocs-en.tos-ap-southeast-1.volces.com/files/audio/seed-audio-prompt-guide/AudioStemExtract_yidanpev54_case_036_vocals_and_sfx_extract_speech1_68ac898f30_1794273168251.wav)

   **Recommended prompt**

   ```text
   Please split this audio into 1 track: The male speaker who ONLY says these exact phrases: 'Al Hafiz', 'Bye bye', 'Okay', 'Salam alaikum', 'Okay, so we have to put it in the bag, I think', 'Uh, we'll take out a few and we'll give it away', 'Okay, look at this bread', 'Salam alaikum', 'This is what, naan?', 'And this one?', 'What is inside?', 'Okay, let's take one of these' (do not include any other phrases in Track 1);
   ```

   **Output**

   [Output from the target-utterance extraction prompt](https://arkdocs-en.tos-ap-southeast-1.volces.com/files/audio/seed-audio-prompt-guide/AudioStemExtract_yidanpev54_case_036_rewritten_extract_speech1_ffcbb994fa_1794273168251.wav)

### Music extraction

#### Explicitly state whether singing or vocals should be included in the music track

1. **If you want pure instrumental BGM with no vocals**

   Simply request `"background music in one track"`.

2. **If you want the singing or vocals kept inside the music track**

   You must explicitly state that the music track includes the vocals or singing.

   **Recommended example: Radio commercial ending with a sung jingle**

> `"Split into tracks: male spoken voice in Track 1, old lady's voice in Track 2, and the entire background music in Track 3 (including the male singing part)."`

3. **If you want spoken dialogue and BGM combined, or music and sound effects combined in one track**

   State the exact combination explicitly:

   * `"Extract the male speakers' voices and the background music merged into a single track; exclude the female voice."`

   * `"Split the audio into two tracks: human voice in Track 1, music and sound effects together in Track 2."`

### Sound effects and ambience extraction

#### Be as specific as possible when naming sound effect targets

Name the exact sound effect you want.

* Avoid overly broad terms such as `"ambient sound"` or `"action sound"` if you only want one specific layer. Using `"ambient sound"` may pull in street traffic, wind, footsteps, and object clatter all at once.

* **Too vague**: `"Extract the ambient sound in one track."`

* **Specific**: `"I only want the rain sound effect in one track; no vocals or BGM."`

* Only use `"all sound effects"` when you intentionally want every non\-musical sound effect merged into a single stem.

#### Describe sound effects by their acoustic texture and mechanism, not visual objects alone

Describe sounds using audible characteristics such as metallic clashing, sharp scraping, low\-frequency rumble, liquid gurgling, and crisp clicking.

* Avoid naming a silent visual noun alone, such as `"the sound of a knife"`, `"the glass"`, or `"the shoes"`.

* Instead, combine the source or material with the acoustic action or texture:

|Avoid: visual or context\-only description |Recommended: acoustic mechanism and texture |
|---|---|
|`"the sound of a knife / sword"` |`"sword metallic slashing/clashing sound"` or `"metallic sword-unsheathing sound"` |
|`"the glass / water sound"` |`"gurgling sound of liquid pouring into a cup"` or `"glass clinking sound"` |
|`"the transition sound"` |`"record-scratch transition sound"` |
|`"the cave / disaster sound"` |`"low rumbling sound of rolling boulders"` |
|`"the players moving on court"` |`"sneakers squeaking/rubbing against the floor"` |
|`"the toys"` |`"wooden/plastic toy clinking and colliding sound"` |
