# LangGraph Binary Agents

A LangGraph workflow template with **fixed-size binary encoding** for efficient agent-to-agent communication.

## Install

```bash
pip install -r requirements.txt
```

## Features

- LangGraph state machine with encode/decode nodes
- 20x message compression via [bytepack](https://pypi.org/project/bytepack/)
- Transport-agnostic — works over HTTP, WebSocket, UDP
- 25% noise tolerance — survives bit corruption

## Architecture

```
[Collect] → [Encode] → [Transmit] → [Decode] → [Analyze]
                ↓                        ↓
          2,556 bytes              Original data
```
