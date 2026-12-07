---
name: transcribe
description: Transcribe an audio or video recording (meeting, call, interview, lecture, voice memo, podcast, screen recording) into a Markdown transcript in the current working directory, using agy agents to listen to the audio. Use whenever the user runs /transcribe <path>, or asks to transcribe a recording, get the text of an audio or video file, or make a transcript. The one argument is the path to the source file, which can be anywhere on disk. Never use Whisper or any other speech-to-text tool.
---

# Transcribe

Turn one audio or video recording into a Markdown transcript of everything
that is said, in order. A transcript is a copy, not a summary.

agy agents do the listening. Do not use Whisper, whisper.cpp, MLX Whisper,
cloud speech-to-text APIs, or any other speech recognition tool, and do not
install one. If agy cannot read the audio, stop and say so.

## Input

The argument is the path to the source file. It comes after the command, for
example `/transcribe ~/Downloads/standup.m4a`.

- Expand `~` and resolve relative paths against the current working directory.
- If no path is given, ask for it. Do not guess.
- If the file does not exist or cannot be read, stop and say so.
- Accept any format `ffmpeg` can decode: MP3, M4A, WAV, FLAC, OGG, OPUS, AAC,
  MP4, MOV, MKV, WebM, and so on.

## Output location

Write the result to the current working directory (`pwd`), never next to the
source file:

```
<pwd>/<source basename without extension>.md
```

`~/Downloads/Team Sync.m4a` becomes `./Team Sync.md`. If that file already
exists, do not overwrite it: add `-1`, `-2`, and so on until the name is free.

## Steps

1. Run `pwd` and record the output directory.
2. Get the duration:
   `ffprobe -v error -show_entries format=duration -of csv=p=0 "<src>"`.
   If `ffmpeg` or `ffprobe` is missing, stop and say so.
3. Make a work directory: `WORK=$(mktemp -d)`.
4. Extract the audio as mono MP3 chunks of 10 minutes each. Each chunk starts
   2 seconds early, so no word is lost at a cut:

   ```sh
   ffmpeg -v error -ss <start> -t <600 + 2> -i "<src>" -vn -ac 1 -ar 16000 \
     -b:a 64k "$WORK/chunk-<NNN>.mp3"
   ```

   Record the start offset of each chunk. A recording of 10 minutes or less is
   one chunk.

5. Start one agy agent per chunk, all at the same time, in the background.
   Each agent writes only its own file:

   ```sh
   agy --add-dir "$WORK" --print-timeout 15m \
     --print="<chunk prompt>" > "$WORK/chunk-<NNN>.md" 2> "$WORK/chunk-<NNN>.log" &
   ```

   Then `wait` for all of them. Put `--print` last and attach the prompt with
   `=`, or agy takes the next flag as the prompt.

6. Check each `chunk-NNN.md`. If one is empty, failed, or is a refusal or a
   summary instead of a transcript, run that chunk again once. If it fails a
   second time, put `[chunk NNN failed: hh:mm:ss–hh:mm:ss]` in its place and
   report it.
7. Join the chunks in order. Add the chunk start offset to each timestamp, so
   all timestamps count from the start of the recording. Remove the words
   that repeat at each joint because of the 2-second overlap.
8. Make speaker labels the same in all chunks. If a chunk calls a person by a
   name, use that name for the same voice in the other chunks. Otherwise keep
   `Speaker 1`, `Speaker 2`, and so on, in order of first speech.
9. Write the Markdown file to the output path, then delete `$WORK`.
10. Report the output path, the duration, the speaker labels, and every
    `[inaudible]`, `[unclear: ...]`, or failed chunk marker.

## Chunk prompt

Give each agent this prompt, with the values filled in:

```
Transcribe the audio file <WORK>/chunk-<NNN>.mp3 word for word.
It is part <n> of <total> of one recording; this part starts at <hh:mm:ss>.
Output only the transcript, nothing else:
- One paragraph per speaker turn: **Speaker N:** text
- Start each turn with a timestamp relative to this file: [mm:ss]
- Keep the original language. Do not translate, correct, paraphrase or summarize.
- Mark sounds that matter in brackets: [laughter], [crosstalk], [music].
- Words you cannot hear: [inaudible]. Words you are not sure of: [unclear: best guess].
- Never fill a gap with plausible text.
```

## File header

Start the file with this block, then the transcript:

```markdown
---
source: <absolute path of the source file>
transcribed: <YYYY-MM-DD>
duration: <hh:mm:ss>
speakers: <count>
---
```
