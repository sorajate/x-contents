---
name: agy-media-analysis
description: Analyze local video or audio content with the signed-in Google Antigravity CLI and Gemini native multimodal understanding. Use this as the first choice for describing, transcribing, summarizing, reviewing, or answering questions about media files in the active workspace; do not use it for media generation, editing, conversion, pure codec/metadata inspection, or API/SDK workflows.
---

# Agy Media Analysis

Use `agy` before frame extraction, speech-to-text utilities, or other indirect routes when the task requires understanding the content of a local video or audio file. This workflow uses the user's Antigravity subscription session, not an API key or SDK.

## Operating invariants

- Let the Antigravity agent pick up the media itself with `view_file`. Do not ask the user to attach it manually before trying this route.
- Launch `agy` with the active workspace root as its process working directory. Do not use `--new-project`.
- Do not pass a filesystem path or Codex project ID to `--project`; that flag accepts an Antigravity project ID. Use it only when the user explicitly supplies or selects one.
- Keep the target inside the active workspace unless the user explicitly authorizes another folder. For a multi-folder workspace, launch from the primary root and add an authorized secondary root with `--add-dir` when needed.
- Use forward slashes in paths embedded in prompts so Windows terminal escaping does not remove backslashes.
- Permit only `view_file` for primary media comprehension. Do not let `agy` substitute `ffmpeg`, `ffprobe`, shell commands, metadata, OCR, frame extraction, browser tools, transcripts, or filename inference for native media input.
- A single user turn may contain an initial agent response, a `view_file` tool step, and a second agent response. Wait for the complete agent loop and final result.

## Build the analysis request

Resolve the active workspace root and media file to absolute paths. Confirm that the file exists and is within an authorized workspace root before invoking `agy`.

Construct a prompt containing:

1. The exact workspace root and media path.
2. An instruction to call `view_file` first so the actual media bytes become native Gemini multimodal input in the following model step.
3. The user's requested analysis, copied faithfully under `Additional analysis requirements`. Add any requested facts, questions, output format, language, timestamps, speakers, comparison criteria, or areas of focus here.
4. A requirement to begin successful output with `NATIVE_MEDIA_ATTACHED`; otherwise return `CANNOT_ATTACH_NATIVE_MEDIA`.

For a broad video request, ask for chronological visuals, actions and changes, speech and other audible sounds, on-screen text, and uncertainties. For a broad audio request, ask for timestamped transcription where practical, speakers, language, non-speech sounds, tone, summary, and uncertainties. For a narrow request, include only the relevant fields plus uncertainty.

Tell the model to distinguish "no audible content detected" from "the file has no audio stream." Native perception alone cannot establish codec or stream metadata.

## Choose the media transport

For a supported video file, pass the original file directly to `view_file`.

Antigravity CLI 1.1.16 rejects standalone `audio/mpeg` and `audio/wav` in `view_file`. For a standalone audio source, create a temporary MP4 waveform carrier inside `<workspace>/.tmp/agy-media-analysis-<run-id>/`. The carrier must contain the source audio as its audible track; the waveform is only a neutral moving visual that makes the file acceptable to the video input path. This deterministic packaging step is not content analysis, transcription, or a substitute for Gemini listening to the audio.

```powershell
$workspaceRoot = (Get-Location).Path
$sourceAudioPath = (Resolve-Path -LiteralPath '<audio-path>').Path
$runId = [guid]::NewGuid().ToString('N')
$carrierDirectory = Join-Path $workspaceRoot ".tmp\agy-media-analysis-$runId"
$analysisMediaPath = Join-Path $carrierDirectory 'audio-waveform-carrier.mp4'

New-Item -ItemType Directory -Path $carrierDirectory | Out-Null
ffmpeg -hide_banner -loglevel error `
  -i $sourceAudioPath `
  -filter_complex '[0:a]showwaves=s=640x360:mode=line:rate=25:colors=white,format=yuv420p[v]' `
  -map '[v]' -map '0:a:0' `
  -c:v libx264 -preset veryfast -c:a aac -b:a 192k `
  -shortest -movflags +faststart `
  $analysisMediaPath

if ($LASTEXITCODE -ne 0 -or -not (Test-Path -LiteralPath $analysisMediaPath)) {
    throw 'Could not create the temporary audio carrier.'
}
```

Use `$analysisMediaPath` as `<media-path>` in the headless template below.

For this branch, add the following transport note to the analysis prompt:

```text
This MP4 is an audio waveform carrier created from a standalone audio file. It
contains the source's audible content as its audio track. Analyze only the
actual audio track. Ignore the waveform visual and never infer spoken words from
its shape.
```

Preserve the source audio. After capturing and validating the final `agy` result, remove only the exact carrier run directory after confirming it resolves beneath `<workspace>/.tmp/` and contains only the generated carrier.

## Run headlessly

Prefer `gemini-3.8-flash-high` when it is available in `agy models`. If unavailable, choose the closest signed-in Gemini Flash High option reported by the CLI and disclose the substitution.

Use `stream-json` so the tool trajectory is observable. On this Windows setup, headless `view_file` may require `--dangerously-skip-permissions`; combine it with `--sandbox`, an exact in-workspace target, and a prompt that permits only `view_file`:

```powershell
$workspaceRoot = (Get-Location).Path
$mediaPath = (Resolve-Path -LiteralPath '<media-path>').Path
$relativeMediaPath = [System.IO.Path]::GetRelativePath($workspaceRoot, $mediaPath)

if ([System.IO.Path]::IsPathRooted($relativeMediaPath) -or
    $relativeMediaPath -eq '..' -or
    $relativeMediaPath.StartsWith('..' + [System.IO.Path]::DirectorySeparatorChar)) {
    throw 'Media file is outside the active workspace.'
}

$workspaceForPrompt = $workspaceRoot.Replace('\', '/')
$mediaForPrompt = $mediaPath.Replace('\', '/')
$additionalRequirements = @'
<user-requested questions, details, language, and output format>
'@
$mediaTransportNote = @'
<direct-video note, or the required standalone-audio carrier note>
'@

# Normalize Windows separators for prompt transport.
$workspaceForPrompt = $workspaceRoot.Replace([char]92, [char]47)
$mediaForPrompt = $mediaPath.Replace([char]92, [char]47)

$agyPrompt = @"
Workspace root: $workspaceForPrompt
Media path: $mediaForPrompt

$mediaTransportNote

Act as an agent. First use view_file on the exact media path above so the actual
media content becomes native Gemini multimodal input in your next model
step. Only after that succeeds, analyze the media.

Use view_file only, and only for the exact media path above. Do not use shell,
run_command, ffmpeg, ffprobe, metadata inspection, OCR utilities, frame
extraction, browser tools, external services, pre-existing transcripts, or
filename-based inference.

Additional analysis requirements:
$additionalRequirements

If view_file does not deliver the actual media as native multimodal input, reply
exactly CANNOT_ATTACH_NATIVE_MEDIA. If it succeeds, begin the final answer with
NATIVE_MEDIA_ATTACHED. Distinguish inaudible content from absence of an audio
stream, and state uncertainties rather than inventing details.
"@

agy -p $agyPrompt `
  --model gemini-3.8-flash-high `
  --sandbox `
  --dangerously-skip-permissions `
  --output-format stream-json `
  --print-timeout 10m
```

`--dangerously-skip-permissions` approves every tool request, so use it only for this constrained, read-only, in-workspace analysis. Do not use it when the prompt asks Antigravity to write files, execute commands, browse, contact services, or perform unrelated actions.

## Verify and report

Before trusting the answer, verify the stream shows all of these:

- `init.cwd` equals the intended workspace root.
- The only tool step is `view_file`.
- `view_file` targets the exact authorized media path and finishes with `DONE`.
- The final response begins with `NATIVE_MEDIA_ATTACHED` and the result status is `SUCCESS`.

If any other tool is requested, the path differs, the read fails, or the marker is absent, report the exact failure and do not present the analysis as native media understanding.

For important claims or inconsistent outputs, run a second targeted `agy` analysis that asks about the disputed timestamps or sounds. Use metadata or extraction tools only when the user asks for technical properties or authorizes an independent validation step; label those results separately from Gemini's native content analysis.

Except for the validated standalone-audio carrier above, if the format or size cannot be loaded directly, report the exact CLI error and ask before converting, splitting, or transcoding the source. Preserve the original media.
