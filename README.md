# Stream-Codec: Resilient LLM Stream Parser & Tool-Call JSON Recovery Engine

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://python.org)
[![Dependencies](https://img.shields.io/badge/Dependencies-0%20Pip-emerald.svg)](#deliverables)
[![QA](https://img.shields.io/badge/QA%20Audit-100%25%20Pass-green.svg)](#deliverables)
[![License](https://img.shields.io/badge/License-As--Is%20Commercial-blueviolet.svg)](LICENSE)
[![Whop](https://img.shields.io/badge/Whop-Instant%20Access-cyan.svg)](https://whop.com/checkout/plan_DvX6o3dyzyCDK)

![Architecture Banner](banner.jpg)

> **Official Technical Specification & Architecture Hub**  
> **Instant Access & Full Uncompiled Source Code:** [Stream-Codec: Resilient LLM Stream Parser & Tool-Call JSON Recovery Engine on Whop ($29 USD)](https://whop.com/checkout/plan_DvX6o3dyzyCDK)  
> **Interactive Portal & Documentation:** [https://sparkgrin-labs.github.io/articles/stream-codec.html](https://sparkgrin-labs.github.io/articles/stream-codec.html)

---

## Overview
When Python AI agents consume streaming tool calls from local inference servers (**Ollama**, **vLLM**, **llama.cpp**) or cloud endpoints (**OpenAI SSE**, **Anthropic SSE**), raw byte streams routinely fail on split multi-byte UTF-8 chunks, markdown/XML-wrapped or truncated JSON payloads, interleaved multi-tool indices, and argument type drift. **Stream-Codec** provides deterministic stream framing, structural JSON recovery with explicit provenance, and JSON Schema validation in 100% Python 3.10+ Standard Library.

### Core Failure Modes Eliminated
| Failure Mode | Standard Naive Stream Parser | Stream-Codec Guarantee |
|---|---|---|
| **Cross-Chunk UTF-8 & Frame Splits** | `.decode('utf-8')` and `.split('\n')` raise `UnicodeDecodeError` or drop frames | Stateful incremental UTF-8 decoder + SSE/NDJSON framer survives 1-byte TCP splits |
| **Malformed & Truncated Tool JSON** | Markdown fences, `<tool_call>` tags, trailing commas & `max_tokens` cutoffs crash `json.loads()` | Single-pass structural repairer strips wrappers, fixes commas/escapes, closes LIFO containers & records `repair_ops` |
| **Interleaved Parallel Tool Collisions** | Naive concatenation corrupts arguments across parallel tool calls | Index-keyed accumulator isolates OpenAI/vLLM SSE, Anthropic `input_json_delta`, and Ollama NDJSON slots |
| **Schema Drift & Stream Memory OOMs** | `"42"` vs `42` breaks typed handlers; runaway loops exhaust RAM | Zero-dependency JSON Schema validator with safe scalar coercion + hard `max_buffer_bytes`, `max_json_depth` & `max_tool_calls` limits |

### Quickstart Integration Snippet
```python
from stream_codec import StreamCodec, CodecConfig, ParseStatus

schemas = {
    "query_database": {
        "type": "object",
        "required": ["table", "limit"],
        "properties": {
            "table": {"type": "string", "minLength": 1},
            "limit": {"type": "integer", "minimum": 1, "maximum": 500},
        },
    }
}

codec = StreamCodec(CodecConfig(coerce_types=True), schemas=schemas)
for chunk in raw_sse_or_ndjson_byte_stream:
    codec.feed(chunk)

summary = codec.finalize()
for call in summary.tool_calls:
    if call.status in (ParseStatus.VALID, ParseStatus.REPAIRED) and call.schema_valid:
        print(call.name, call.arguments, call.repair_ops)
```

### Empirical Benchmarks
- **Zero Pip Dependencies:** 100% Python 3.10+ Standard Library (`codecs`, `json`, `re`, `dataclasses`).
- **Malformed JSON Repair Latency:** ~56 us/call average across 1,000 malformed/fenced payloads.
- **SSE Stream Throughput:** ~3.0 ms for 502 frames (~164,000+ frames/sec).
- **Test Suite:** 20/20 certified black-box assertion harness (100% pass).

---

## Deliverables in Paid Commercial Package ($29 USD)
Purchasing this standalone codebase grants perpetual, royalty-free commercial access to:
- **Full Uncompiled Source Code:** 100% Python Standard Library implementation.
- **Certified QA Test Harness:** Standalone assertion suite verifying all edge cases.
- **Schema & Configurations:** Production-ready JSON configuration schemas.
- **Lifetime As-Is Commercial License:** Modify, inspect, and embed in unlimited individual and commercial deployments.

**[Download Complete Codebase on Whop ($29 USD)](https://whop.com/checkout/plan_DvX6o3dyzyCDK)**

---

## Legal & License Terms
Distributed under the **As-Is (No Support Included)** Commercial License by **Open Automation Collective / Sparkgrin@Labs**.  
The software is provided 'as is', without warranty of any kind. This purchase grants lifetime source code access for individual/commercial deployment. No ongoing maintenance, feature requests, or technical support tickets are included.
