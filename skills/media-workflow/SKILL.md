---
name: media-workflow
description: >-
  Coordinate JsonCut, fal.ai, and ElevenLabs MCP tools for media generation,
  voiceovers, sound effects, video assembly, and agent management. Use when
  creating images, video, audio, or editable media projects with this plugin.
---

# AI Media Studio Workflow

This plugin connects three remote MCP servers:

- **JsonCut (`jsoncut`)**: Editable image and video projects, templates, media library management, visual review frames/contact sheets, and final rendering.
- **fal.ai (`fal`)**: Searching, running, and chaining 1,000+ generative AI models for images, video, audio, and 3D assets.
- **ElevenLabs (`elevenlabs`)**: Voiceovers (TTS), voice design, transcription, sound effects, music, image/video Flows, and ElevenAgents management.

## Server Selection & Guardrails

1. **JsonCut**:
   - Call `jsoncut_get_authoring_guide` once at the start of a creation task (also confirms the full endpoint is connected if only `jsoncut_*` tools appear).
   - For templates, inspect with `jsoncut_get_template_inputs` before rendering; do not guess input fields from titles or thumbnails.
   - Keep iterative edits in a durable project, request visual review frames or a contact sheet to check output, fix only visible issues, then render the final version.
   - Never ask the model to type binary Base64 for large media; import supported HTTPS URLs (`jsoncut_import_host_file`) or use upload tickets / Studio upload handoff.

2. **fal.ai**:
   - Search and inspect available models and parameters before running expensive generations.

3. **ElevenLabs**:
   - Image, video, and speech generations return multiple variations/takes by default; ask or confirm which variation to carry forward.
   - Do **not** retry a generation that is still running—each retry starts and bills a new generation.
   - Signed links returned on `elevenlabsusercontent.com` expire in roughly two hours; fetch the generation again or import it promptly into JsonCut if building a final project.
