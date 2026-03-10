# L'AmIe: Agentic Music Intelligence Engine 🎧🤖

![Python](https://img.shields.io/badge/python-3.10+-blue.svg)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-Vertex_AI_|_Cloud_Run-4285F4.svg)
![Protocol](https://img.shields.io/badge/protocol-MCP_|_WebSocket_|_MIDI-success.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

**L'AmIe** (a play on the French word for "friend" and my name Lam) is an edge-to-cloud bridge that allows Large Language Models agents to autonomously interact with local Digital Audio Workstations (DAWs) like FL Studio. I envisage this to be the very first stone in a whole AI Agent ecosystem that allows users to accompany in the process of "Generating" something, not just as a boss who approves things.

Music Producing has been around in my mind for a long time. As a music lover who tells story (or simply deposit his past with nuanced emotions through the notes), I have always wanted to produce my own music. However, with a lack of professional music production expertise, it created much friction to create a song that could be published. By treating music production as a robust data pipeline, L'AmIe removes the technical friction of audio engineering. It utilizes a **Directed Acyclic Graph (DAG)** for state management, allowing an AI agent to execute precise, non-destructive mixing and mastering tasks. This project bridges the gap between raw creative passion and professional-grade technical execution, democratizing access to high-level music production.

---

## 🚀 The Engineering Challenge

Current AI music tools focus on *generative* audio (text-to-audio). L'AmIe solves the **"Computer Use" and deterministic workflow problem**. 

Traditional DAWs save massive, binary state files that are incompatible with dynamic AI collaboration. L'AmIe introduces an **Audio Lineage Engine**, inspired by PySpark's RDD lineage. Instead of saving heavy `.wav` files at every step, L'AmIe tracks every AI transformation (EQ, Compression, Leveling) as a reproducible, fault-tolerant JSON recipe.

## 🏗️ System Architecture

L'AmIe separates heavy LLM reasoning from latency-sensitive audio processing through a distributed, IoT-style edge-to-cloud architecture:

1. **Front-End (`/web`):** React-based conversational UI hosted on Firebase.
2. **Cloud Back-End (`/api`):** Python FastAPI service deployed on Google Cloud Run. Manages state, RAG context, and the Vertex AI orchestration loop.
3. **The Brain (`Vertex AI`):** Gemini 3 Pro uses Model Context Protocol (MCP) tool-calling to determine the exact audio engineering steps required.
4. **Local Daemon (`/daemon`):** A lightweight Python client running locally that intercepts WebSocket payloads and routes them to the DAW via the FL Studio MIDI Scripting API.

---

## 📊 The Audio Lineage DAG (Data Structure)

L'AmIe stores the state of a song as a functional execution graph. Here is an example of the schema the AI agent generates and the local daemon executes:

```json
{
  "version_id": "v1.0.4-beta",
  "timestamp": "2026-03-09T18:44:22Z",
  "parent_state_id": "v1.0.3-beta",
  "dag_transformations": [
    {
      "node_id": "tx_001",
      "action": "insert_plugin",
      "target_track": "Master Bus",
      "plugin_name": "Fruity Parametric EQ 2",
      "parameters": null,
      "dependencies": []
    },
    {
      "node_id": "tx_002",
      "action": "set_parameter",
      "target_track": "Master Bus",
      "plugin_name": "Fruity Parametric EQ 2",
      "parameters": {
        "band": 1,
        "type": "high_pass",
        "freq_hz": 30.5,
        "q_factor": 1.2
      },
      "dependencies": ["tx_001"]
    }
  ],
  "ai_reasoning_log": "Applied a 30Hz high-pass filter to the master bus to remove sub-harmonic mud and increase overall headroom for the limiter."
}
