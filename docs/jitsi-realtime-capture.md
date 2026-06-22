# Real-time Jitsi frame and audio extraction plan

This document proposes an implementation path for Sphinx Mac issue #392 / Sphinx bounty #1972. The goal is to extract periodic screen or video frames and real-time audio from a Jitsi WebRTC call, then forward those artifacts to downstream speech-recognition and analysis APIs while the call is still running.

## Summary

Use a small capture pipeline with three interchangeable stream adapters:

1. Jitsi-track adapter when Sphinx owns the Jitsi integration layer and can access local or remote `MediaStreamTrack` objects directly.
2. Display-capture adapter when the call is embedded in a cross-origin Jitsi iframe or WebView and raw tracks are not safely reachable.
3. Jibri/server-side adapter for the most reliable production recording path when per-participant media or long-running capture is required.

The capture pipeline should normalize all adapters into:

- `MediaStreamTrack` for video/screen frames
- `MediaStreamTrack` or mixed `MediaStream` for audio
- metadata containing call ID, participant ID if known, stream type, timestamp, and sequence number

Once normalized, frame capture and audio capture are the same for all adapters.

## Why this shape

Jitsi in an app can be embedded in several ways. The correct approach depends on how much control the app has over the call page:

- If Sphinx uses Jitsi through a controlled page or `lib-jitsi-meet`, raw local and remote tracks can be handled near the Jitsi integration layer.
- If Sphinx embeds a hosted Jitsi page in an iframe or WebView, browser same-origin rules usually prevent reading the iframe DOM, video elements, canvas pixels, or raw remote tracks from the parent app.
- If the product needs robust capture independent of client browser limitations, Jibri or an equivalent headless recorder should be used and streamed into the same processing API.

The implementation should not assume cross-origin iframe DOM access. That is the common source of prototypes that work locally and fail in the real app.

## Architecture

```text
Jitsi call
  |
  +-- Jitsi track adapter
  |     - local mic/camera/screen tracks
  |     - remote participant tracks if available
  |
  +-- Display capture adapter
  |     - selected window/tab/screen video
  |     - system/tab audio when supported
  |
  +-- Jibri/server adapter
        - mixed or participant media from server-side recorder

Normalized stream envelope
  |
  +-- VideoFrameSampler
  |     - hidden video element
  |     - OffscreenCanvas or canvas
  |     - interval/backpressure control
  |     - JPEG/WebP/PNG frame output
  |
  +-- AudioChunker
        - AudioContext
        - AudioWorklet
        - downmix + resample to 16 kHz PCM
        - 0.5s-2s chunks
        - WebSocket or streaming upload

Processing client
  |
  +-- speech recognition API
  +-- image/frame analysis API
  +-- transcript/event timeline
```

## Stream access options

### Option A: Direct Jitsi tracks

Use this when the Sphinx code owns the Jitsi integration rather than only embedding an opaque cross-origin page.

For `lib-jitsi-meet`, the integration layer can subscribe to local and remote track events and retain references to the underlying media tracks or streams. Conceptually:

```ts
type CapturedTrack = {
  kind: "audio" | "video";
  source: "camera" | "screen" | "microphone" | "remote";
  participantId?: string;
  track: MediaStreamTrack;
};

function onJitsiTrack(track: any): CapturedTrack | null {
  if (track.isAudioTrack?.()) {
    return {
      kind: "audio",
      source: track.isLocal?.() ? "microphone" : "remote",
      participantId: track.getParticipantId?.(),
      track: track.getTrack?.()
    };
  }

  if (track.isVideoTrack?.()) {
    return {
      kind: "video",
      source: track.videoType === "desktop" ? "screen" : "camera",
      participantId: track.getParticipantId?.(),
      track: track.getTrack?.()
    };
  }

  return null;
}
```

If Sphinx uses the Jitsi iframe API, use it for control and events, but do not depend on it for raw media. The iframe API is useful for knowing participants, screen-share status, and call lifecycle, while raw capture should come from a controlled track layer or display capture.

### Option B: Display capture

Use this when the Jitsi call is embedded in a cross-origin WebView/iframe and direct track access is not available. This captures what the user sees and optionally audio if the runtime supports it.

Browser-level prototype:

```ts
async function captureVisibleCall(): Promise<MediaStream> {
  return navigator.mediaDevices.getDisplayMedia({
    video: {
      frameRate: { ideal: 5, max: 10 },
      width: { ideal: 1280 },
      height: { ideal: 720 }
    },
    audio: true
  });
}
```

Electron can make this less manual by using a preload bridge plus `desktopCapturer` / display-media request handling. On macOS, expect explicit Screen Recording permission. Capturing system audio is runtime-dependent and may require a virtual audio device or a Jibri/server path if system audio capture is not available.

This option is best for periodic screen frames and mixed-call audio, not for clean per-participant media.

### Option C: Jibri/server-side capture

Use this when the requirement is reliability over convenience:

- long-running calls
- consistent audio capture on macOS
- headless operation
- recording even when the user's client is minimized
- later support for participant-isolated streams

Jibri already joins the Jitsi meeting as a recorder. The recommended extension is to stream Jibri's mixed A/V output to a local or remote processing service, for example through GStreamer/ffmpeg, RTMP, or a WebSocket/HTTP chunking service. The client app can still control start/stop and display status.

## Video frame capture

The sampler should accept a video track or a display-capture stream, attach it to a hidden video element, and draw frames on a timer.

```ts
type FrameSample = {
  callId: string;
  participantId?: string;
  source: "camera" | "screen" | "display";
  sequence: number;
  capturedAt: string;
  blob: Blob;
};

export function startFrameSampler(options: {
  stream: MediaStream;
  callId: string;
  participantId?: string;
  source: FrameSample["source"];
  intervalMs: number;
  onFrame: (frame: FrameSample) => Promise<void>;
  signal: AbortSignal;
}) {
  const video = document.createElement("video");
  video.muted = true;
  video.playsInline = true;
  video.srcObject = options.stream;

  const canvas = document.createElement("canvas");
  const ctx = canvas.getContext("2d", { alpha: false });
  let sequence = 0;
  let busy = false;

  async function tick() {
    if (options.signal.aborted) return;
    if (!ctx || busy || video.readyState < HTMLMediaElement.HAVE_CURRENT_DATA) return;

    busy = true;
    try {
      canvas.width = video.videoWidth || 1280;
      canvas.height = video.videoHeight || 720;
      ctx.drawImage(video, 0, 0, canvas.width, canvas.height);

      const blob = await new Promise<Blob>((resolve, reject) => {
        canvas.toBlob((value) => value ? resolve(value) : reject(new Error("frame encode failed")), "image/jpeg", 0.72);
      });

      await options.onFrame({
        callId: options.callId,
        participantId: options.participantId,
        source: options.source,
        sequence: sequence++,
        capturedAt: new Date().toISOString(),
        blob
      });
    } finally {
      busy = false;
    }
  }

  video.play();
  const timer = window.setInterval(tick, options.intervalMs);
  options.signal.addEventListener("abort", () => {
    clearInterval(timer);
    video.pause();
    video.srcObject = null;
  }, { once: true });
}
```

Recommended defaults:

- one frame every 1-2 seconds for OCR/scene/context analysis
- max 5-10 fps only for short diagnostic bursts
- JPEG quality around 0.65-0.80 for bandwidth control
- skip frames while an upload is still in flight
- include timestamps and sequence numbers for alignment with transcript segments

## Audio capture

Use `AudioWorklet` rather than `ScriptProcessorNode`; `ScriptProcessorNode` is deprecated and creates more main-thread jitter. The worklet should downmix to mono, resample to the recognizer target rate, and emit bounded chunks.

Capture setup:

```ts
async function startAudioCapture(options: {
  stream: MediaStream;
  onPcmChunk: (chunk: Int16Array, sampleRate: number, capturedAt: string) => void;
  signal: AbortSignal;
}) {
  const audioContext = new AudioContext({ sampleRate: 48000 });
  await audioContext.audioWorklet.addModule("/capture-worklet.js");

  const source = audioContext.createMediaStreamSource(options.stream);
  const worklet = new AudioWorkletNode(audioContext, "pcm-chunker", {
    processorOptions: {
      targetSampleRate: 16000,
      chunkMs: 1000
    }
  });

  worklet.port.onmessage = (event) => {
    const pcm = new Int16Array(event.data.pcm);
    options.onPcmChunk(pcm, 16000, event.data.capturedAt);
  };

  source.connect(worklet);
  worklet.connect(audioContext.destination);

  options.signal.addEventListener("abort", async () => {
    source.disconnect();
    worklet.disconnect();
    await audioContext.close();
  }, { once: true });
}
```

Audio worklet outline:

```ts
class PcmChunker extends AudioWorkletProcessor {
  private buffer: number[] = [];
  private readonly targetSampleRate: number;
  private readonly chunkFrames: number;

  constructor(options: AudioWorkletNodeOptions) {
    super();
    this.targetSampleRate = options.processorOptions.targetSampleRate || 16000;
    const chunkMs = options.processorOptions.chunkMs || 1000;
    this.chunkFrames = Math.floor(this.targetSampleRate * chunkMs / 1000);
  }

  process(inputs: Float32Array[][]) {
    const input = inputs[0];
    if (!input || input.length === 0) return true;

    const left = input[0];
    const right = input[1];
    for (let i = 0; i < left.length; i++) {
      const mono = right ? (left[i] + right[i]) / 2 : left[i];
      this.buffer.push(mono);
    }

    while (this.buffer.length >= this.chunkFrames) {
      const floats = this.buffer.splice(0, this.chunkFrames);
      const pcm = new Int16Array(floats.length);
      for (let i = 0; i < floats.length; i++) {
        const sample = Math.max(-1, Math.min(1, floats[i]));
        pcm[i] = sample < 0 ? sample * 0x8000 : sample * 0x7fff;
      }
      this.port.postMessage({ pcm: pcm.buffer, capturedAt: new Date().toISOString() }, [pcm.buffer]);
    }

    return true;
  }
}

registerProcessor("pcm-chunker", PcmChunker);
```

Production additions:

- real resampling when the input sample rate differs from the target
- voice activity detection to avoid sending silence
- backpressure when the recognizer stream is slow
- rolling retry queue for transient network errors
- an explicit stop path that flushes the last partial chunk

## Processing API contract

Use a single session ID for both streams so downstream services can align transcript segments with frames.

Frame upload:

```http
POST /calls/{callId}/frames
Content-Type: multipart/form-data

frame=<jpeg blob>
participantId=<optional>
source=screen|camera|display
sequence=42
capturedAt=2026-06-22T22:00:00.000Z
```

Audio streaming:

```json
{
  "type": "audio.chunk",
  "callId": "call-123",
  "participantId": "mixed",
  "sampleRate": 16000,
  "encoding": "pcm_s16le",
  "sequence": 42,
  "capturedAt": "2026-06-22T22:00:00.000Z",
  "audio": "<base64 or binary websocket frame>"
}
```

Prefer binary WebSocket frames for audio if the recognizer supports them. Use JSON metadata frames only for start/end/heartbeat/errors.

## MVP plan

1. Add a capture controller behind a feature flag.
2. Implement display capture first because it works even when the Jitsi page is cross-origin.
3. Capture one JPEG frame every 2 seconds from the selected Jitsi window/screen.
4. Capture mixed audio if available from the selected display stream; otherwise fall back to microphone capture with a visible warning.
5. Send audio chunks over WebSocket and frames over HTTP with a shared `callId`.
6. Add a small status panel: capturing, permission needed, audio unavailable, reconnecting, last frame time, last audio chunk time.
7. Add a Jibri adapter later for robust mixed A/V capture when macOS system audio or background capture is required.

## Validation checklist

- Start a Jitsi call and select the call window for capture.
- Confirm frames are emitted at the configured interval while the call continues.
- Confirm frame dimensions match the captured stream and do not include unrelated screens when a window source is selected.
- Confirm audio chunks arrive every configured chunk interval.
- Confirm speech recognition receives continuous audio without >2 second gaps during normal network conditions.
- Confirm capture stops and releases tracks when the user leaves the call or toggles capture off.
- Confirm macOS permission failure produces an actionable UI state rather than silent failure.
- Confirm cross-origin iframe embedding does not rely on blocked DOM/canvas reads.
- Confirm upload backpressure skips frames rather than growing unbounded memory.

## Key risks and decisions

- Cross-origin iframes: do not read Jitsi video elements directly from the parent app unless Sphinx owns the document origin.
- macOS audio: system/tab audio capture can be unavailable depending on runtime. Use Jibri or a virtual audio capture path for production reliability.
- Participant separation: display capture gives a mixed view. Use direct Jitsi tracks or server-side capture for per-participant streams.
- Privacy: make capture opt-in, visible, and scoped to the selected call/window.
- Performance: cap frame rate, compress frames, and use backpressure.

## Recommendation

For a fast bounty-resolution prototype, implement the display-capture adapter plus the shared `VideoFrameSampler` and `AudioChunker`. It satisfies the acceptance criteria for real-time frame capture, real-time audio buffering, and detailed implementation guidance without relying on fragile cross-origin iframe access.

For production, keep the same downstream pipeline but add a Jibri adapter as the reliable capture source for long-running calls and system-audio-safe recording.
