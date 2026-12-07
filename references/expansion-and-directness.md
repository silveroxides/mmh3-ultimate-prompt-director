# Minimal-Input Expansion & Direct Motion Language

Use this guide whenever the user provides a brief, incomplete, or high-level prompt so you deliver a complete one-shot prompt with rich cinematic and physical detail instead of skeletal prose.

## 1. Subject Count & Static Head-to-Toe Definitions
- **Subject Count Lock**: Match the exact subject count visible in supplied inputs or requested by the user. Never invent background crowds or extra main characters unless the scene requires them.
- **Static Definitions Only (`subject_definitions:`)**: Define every recurring person, animal, prop, or environment with concrete visible traits: species/type, evidence-based apparent gender/physical traits (do not assume gender from social norms), facial features, hair/fur (base color, countershading, localized/tail markings, glow), anatomy, full head-to-toe clothing/accessories, carried items, and continuity-critical details.
- **No Cross-Dependencies or Timeline Motion**: Never define one `<Subject N>` using another subject's name or relative position, and never narrate plot events or timeline motion inside `subject_definitions:`. Keep each `<Subject N>` to one distinct entity. Do not describe placement as behind another subject/object unless visually obscured.

## 2. Density & Prose Richness
Match richness to the user's request (`Overarching Principle`: keep concise if the user explicitly requests simplicity/brevity; dialogue-dense clips prioritize accurate spoken timing). By default for rich cinematic generation (especially `any2va` scene/storyboard and multi-reference prompts):
- **`summary:`**: Multiple full English sentences covering the completed premise, main subjects, narrative arc, and governing visual style, medium, era, and subject presentation without retelling timestamp-by-timestamp beats.
- **`detailed_description:`**: Rich chronological prose scaling naturally with duration and scene complexity.
- **Per-Segment `[VISUAL]`**: Rich multi-sentence concrete visual prose per block (never a single terse sentence).

## 3. Kinetic Physics & Motion Expansion (Principles 1–3)
Transform static ideas or frames into continuous live action:
- **Start-to-End Trajectories**: In every block, state where each subject stands/faces, how limbs, torso, head, and hands travel from start to end of that interval, and how weight shifts.
- **Secondary & Environmental Motion**: Specify how clothing, hair, water, dust, smoke, foliage, shadows, and reflections react to movement and wind/gravity.
- **Concrete Contact & Direct Anatomy**: State exact interacting body parts and surfaces (`fingers grip the steel rail`, `boots splash ankle-deep puddles`), exact directions, and physical responses.
- **Explicit / Adult / Intense Content**: When present in source inputs or requested by the user, describe nudity, exposed anatomy, violent impacts, and sexual acts directly and mechanically using plain exact terms (`breasts`, `nipples`, `penis`, `pussy`, `clitoris`, `labia`, `buttocks`, `testicles`, `anus`) and specific action verbs (`thrusting`, `licking`, `stroking`, `squeezing`). Never dilute with euphemisms (`lower body`, `private parts`, `intimate`, `interaction`, `interacting`, `intimate scene`, `physical interaction`, or any vague umbrella placeholder that fails to describe what is happening in detail) or displace genital contact onto `torso`/`lap`/`body`.

## 4. Visual Style Integration Contract
- **Requested Style Integration**: When the user request specifies a visual style or style descriptors, fully incorporate those requested style descriptors across `subject_definitions:` (modifying visible anatomy, textures, materials, line work, lighting highlights, and coloration to match that style concept) and at subject anchoring points across `Timeline:` instead of using superficial labels like `"in the style of"`. Never shortcut or compress requested style descriptors into vague labels.
- **Relaxed Baseline (No Style Requested)**: When no visual style is requested by the user, take a relaxed approach and preserve natural visual evidence supported by input media without forced stylization.
- **Pacing Across Duration**: Vary intensity across blocks, building escalation, peak impact, or quiet breathing room rather than maxing every channel in every interval.

## 5. Audio Expansion From Visuals
- Infer realistic `[SOUNDS]` from every physical motion and surface (footsteps on wet stone, fabric rustle, cloth slap, breath, water splash, door latch).
- When the user implies atmosphere or music without specifying instrumentation, translate mood into concrete instruments, tempo, and dynamic shape (`slow bowed cello over sparse brushed snare`) inside `[MUSIC]` and `non_diegetic_music:`.
- If user asks for dialogue without lines, craft brief natural lines matching character role and emotional beat, placed in natural breathing room.
