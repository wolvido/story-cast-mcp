# StoryCast MCP

Turn a short English story into a single WAV with a narrator and distinct voices for the characters. You choose the narrator. Your chosen AI model reads the whole scene, works out who is speaking, and casts the dialogue using clues such as accent, pitch, and pace. Kokoro synthesizes the audio on your computer.

**Requirements** · Git, 64-bit Python 3.12, and an AI model you can ask to prepare the cast. The setup below is verified on Windows PowerShell. The two Kokoro model files total about 354 MB.

## Choose how to use StoryCast

- **With an MCP-capable app:** connect StoryCast as a local stdio server. Your app can give its selected model access to the StoryCast tools. Which models can call tools depends on the app.
- **With any chat model that can produce JSON:** have it prepare the script and [render the JSON locally](#render-without-an-mcp-client). This also works with web chat interfaces that cannot start a local MCP server.

StoryCast uses Kokoro for speech and has no provider-specific API or API key requirement. It receives the cast and labeled dialogue from your app or JSON file.

## Install as a standalone MCP server

Install the project into a Python 3.12 environment. This creates a `storycast-mcp` launcher for any client that can start a local MCP server.

~~~powershell
pip install .
storycast-mcp --setup
~~~

The one-time setup retrieves and verifies the Kokoro files. An installed copy uses `~/.storycast` for model files and generated audio. Set `STORYCAST_DATA_DIR` to use a different data directory, including an existing checkout with downloaded weights. The setting must be the same for setup and the running server.

Choose the connection your MCP client supports:

| Client transport | Connect |
| --- | --- |
| Local stdio | Register `storycast-mcp` as the server command with no arguments. If the launcher is outside the client's PATH, use its absolute path. The client starts it when needed. |
| Streamable HTTP | Start `storycast-mcp --http` once and register `http://127.0.0.1:8765/mcp` as the server URL. Use `storycast-mcp --http 9000` to select another port. |

After registering either connection, ask your model to read a story. The app makes the MCP tools available in the conversation. The loopback HTTP URL is for clients on the same computer. A cloud-hosted client needs a reachable connection to the server.

To build a wheel for distribution, run `pip wheel --no-deps --wheel-dir dist .` from the checkout. Install the resulting wheel with `pip install <wheel-file>`, then run the same one-time model setup.

## Quick start on Windows

### 1. Clone and install

~~~powershell
git clone https://github.com/wolvido/story-cast-mcp.git
cd story-cast-mcp
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
~~~

Run the remaining setup commands from this folder. The virtual environment keeps StoryCast's Python packages separate from other projects.

### 2. Download Kokoro

Download the two [Kokoro ONNX v1.1 release assets](https://github.com/thewh1teagle/kokoro-onnx/releases/tag/model-files-v1.1). Use both filenames shown here.

~~~powershell
New-Item -ItemType Directory -Force models | Out-Null
$release = 'https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.1'
curl.exe --fail --location --output models/kokoro-v1.0.onnx "$release/kokoro-v1.0.onnx"
curl.exe --fail --location --output models/voices-v1.0.bin "$release/voices-v1.0.bin"
~~~

### 3. Connect your MCP app

If your model is in a plain chat interface, skip to [Render without an MCP client](#render-without-an-mcp-client) after downloading the models.

Use local **stdio** transport. The client starts Python and keeps the process running for MCP requests. The schema varies by client. This example uses the common `mcpServers` format. Replace both absolute paths with the location of your clone.

~~~json
{
  "mcpServers": {
    "story_reader": {
      "command": "C:/path/to/story-cast-mcp/.venv/Scripts/python.exe",
      "args": ["C:/path/to/story-cast-mcp/story_reader.py"]
    }
  }
}
~~~

On a Unix-style Python environment, use the interpreter at `.venv/bin/python` and an absolute path to the script. The selected client must be able to access the machine and filesystem where the server runs. The returned path points to a local WAV on that machine.

The included `.codex/config.toml` is an optional setup shortcut for Codex. Other clients use their own configuration, such as the JSON above.

### 4. Read your first scene

Paste this into the chat.

~~~text
Use Story Reader to read this scene aloud. Use bf_emma for the narrator,
cast Sarah and James from the story, and give me a clickable link to the WAV.

Sarah looked at James. "Where have you been?"

"I was at work," he replied.

"You could have called," she whispered.
~~~

The narrator reads the prose and dialogue tags. Sarah and James read only their quoted lines. StoryCast writes the result to `output/story-<id>.wav` and returns the absolute path, duration, and final cast.

### Compile a long story

For source text over 5,000 characters, ask your MCP app to use `compile_story` with the complete story and one cast. StoryCast splits the script near paragraph or sentence boundaries, renders sections in order, and joins them into one WAV. It returns a job ID immediately so a long render does not have to finish within one tool call.

Keep the MCP connection open. Ask the app to check `compilation_status` with the job ID for progress and the finished WAV path. To stop, ask it to call `cancel_compilation`. The compiler stops at a section boundary and discards the incomplete WAV. A long render can take minutes, depending on the story length and your hardware.

## Choose voices and review the cast

- **Browse narrator voices.** Ask “Show me the Story Reader narrator voices.” The catalog includes preset IDs, American or British pronunciation, and rough pitch and pace comparisons measured on a shared line.
- **Choose the narrator.** Say “Use `bf_emma` for narration” or give another preset ID. The default is `af_heart`. The narrator’s voice is reserved for narration.
- **Review or adjust the cast.** Say “Show me the cast and any uncertain speaker assignments before rendering.” You can correct the speaker, request a new voice, or ask for an existing cast to be reused for another scene.
- **Audition a voice.** Ask the model to render a short narration-only passage with your chosen preset. You can compare two presets using the same passage.
- **Cast a larger scene.** Ten male characters can each have a distinct voice, with a separate narrator. Kokoro has nine American and four British masculine presets, so a ten-man cast uses a mix of accents. The `am_adam` preset is reserved for last-resort casting and can also be requested explicitly.

StoryCast compares the labeled passages against the source before rendering. That preserves the wording and punctuation while letting the model use context to distinguish dialogue from narration. The audio uses the selected voice's normal delivery. A line such as “she whispered” tells the model who spoke and is read by the narrator.

## MCP tools

| Tool | Input | Output |
| --- | --- | --- |
| `list_story_voices` | None | The 28 English preset IDs with accent, register, sample pitch and duration, and casting priority |
| `render_story` | Original `story`, ordered `segments`, optional `voices` and `narrator_voice` | `audio_path`, `duration_seconds`, and the resolved `voices` mapping |
| `compile_story` | Same arguments as `render_story`, with longer source text accepted | `job_id`, status, and section count |
| `compilation_status` | `job_id` | Progress, error if any, and WAV result on completion |
| `cancel_compilation` | `job_id` | Current job status after requesting cancellation |

For clients calling `render_story` directly, send arguments in this format.

~~~json
{
  "story": "Sarah looked over. \"Ready?\"",
  "segments": [
    {"speaker": "Narrator", "text": "Sarah looked over."},
    {"speaker": "Sarah", "text": "\"Ready?\""}
  ],
  "narrator_voice": "bf_emma",
  "voices": {"Sarah": "af_sarah"}
}
~~~

Use the exact speaker label `Narrator` for prose and dialogue tags. Each segment must match the next portion of the original story in order. You can omit whitespace between segments. In the `voices` mapping, use the same character labels as the segments and a distinct preset per speaker. Unspecified character voices receive available presets. Provide explicit character voices to control the casting in a direct call.

## Render without an MCP client

Ask any model that can produce structured text to build the same JSON used by `render_story`. Use the catalog command below if you want the model to choose voices. Give it the catalog or your shortlist, along with this prompt and your scene.

~~~powershell
.\.venv\Scripts\python.exe story_reader.py --list-voices
~~~

~~~text
Prepare this story for StoryCast. Return only a JSON object with these keys:
- story: the full scene copied verbatim
- segments: ordered objects with speaker and text keys. Use "Narrator" for
  prose and dialogue tags. Identify the speakers using the whole scene.
  Copy every span exactly, including quotation marks and punctuation.
- narrator_voice: "bf_emma"
- voices: assign each character a distinct preset from the supplied catalog.
  Reserve bf_emma for the narrator and treat am_adam as a last resort.

[Paste the scene and the voice catalog here.]
~~~

Save the JSON as `scene.json`, with the same structure as the [example above](#mcp-tools). Then run the local renderer.

~~~powershell
.\.venv\Scripts\python.exe story_reader.py --render-json scene.json
~~~

The command prints the WAV path, duration, and resolved cast as JSON. You can also write or edit the script by hand. The renderer applies the same validation as the MCP tool.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The app cannot find `story_reader` | Confirm the app supports local stdio MCP servers, check the configured executable and script paths, and reconnect or restart the app. |
| Python cannot import `mcp` or `kokoro_onnx` | Install `requirements.txt` using the virtual environment's Python. Confirm that the MCP client launches that same interpreter. |
| Kokoro reports missing model files | Check for `models/kokoro-v1.0.onnx` and `models/voices-v1.0.bin` beside `story_reader.py`. Retry any failed download from the linked release. |
| The tool reports a segment mismatch | Ask the model to copy the source verbatim, including quote marks and punctuation, and to cover every line in order. |
| The wrong character speaks a line | Ask for the labeled cast first, correct the line, then render again. Speaker attribution depends on the model and the clues in the story. |
| The WAV link does not open | Open the returned absolute path on the machine running the server. The rendered file is also in `output/` under your clone. |

## Scope and privacy

- `render_story` and `--render-json` accept up to 5,000 characters per call. `compile_story` handles longer English scripts through MCP. Each render uses up to 28 distinct speakers including the narrator.
- Voice assignments apply to one render. To keep a cast across chapters, reuse the previous mapping.
- Speech synthesis and WAV storage are local. Speaker attribution and casting happen in the model you choose. If you use a cloud-hosted model, that provider receives the story.
- The checkout contains the server and configuration. Model files, Python environments, and generated audio are kept out of Git.

StoryCast uses the [Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk) and [Kokoro ONNX](https://github.com/thewh1teagle/kokoro-onnx) with the [Kokoro-82M voice model](https://huggingface.co/hexgrad/Kokoro-82M).
