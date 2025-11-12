# Overview

This is a Free Fire game bot/automation tool built in Python for the **Bangladesh (BD) OB51 server**. The application interacts with the Free Fire game servers using network sockets, handles encrypted communication via AES encryption, and processes Protocol Buffer messages for game data serialization. The bot can perform various automated tasks such as logging in, managing game sessions, sending invites, and interacting with game features.

The core functionality revolves around reverse-engineering game protocols, encrypting/decrypting network packets, and automating gameplay interactions through socket connections.

**Server Configuration**: This bot is configured exclusively for the Bangladesh (BD) server with no dual-server support.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Network Communication Layer

**Problem**: Need to communicate with Free Fire game servers using custom binary protocols.

**Solution**: Socket-based TCP client (`client.py`) that establishes connections to game servers, sends authentication tokens, and maintains persistent connections for bidirectional communication.

**Architecture Details**:
- Custom `FF_CLIENT` class handles socket lifecycle (connect, send, receive)
- Threading used for asynchronous message reception
- Hexadecimal token-based authentication
- Raw binary packet transmission over TCP

**Pros**: Direct low-level control over network communication; efficient binary protocol handling.

**Cons**: Requires manual protocol implementation; brittle to server-side changes.

## Encryption & Security

**Problem**: Game packets are encrypted and need secure transmission.

**Solution**: AES-CBC encryption with hardcoded 16-byte keys and IVs for packet encryption/decryption.

**Architecture Details**:
- AES-CBC mode with PKCS7 padding (`pycryptodome` library)
- Hardcoded encryption keys stored in `secret.py` and embedded in utility functions
- Separate encryption functions for API calls vs game packets (`utils.py`, `important_zitado.py`)
- Key: `Yg&tc%DEuh6%Zc^8`, IV: `6oyZDr22E3ychjM%`

**Alternatives Considered**: Dynamic key exchange was not implemented, likely due to reverse-engineering constraints.

**Pros**: Standard cryptographic algorithms; relatively simple implementation.

**Cons**: Hardcoded credentials pose security risks; no key rotation mechanism.

## Protocol Buffer Message Handling

**Problem**: Game uses Protocol Buffers for structured data serialization.

**Solution**: Generated Python Protocol Buffer files (`*_pb2.py`) from `.proto` definitions, with custom parsers for unknown message structures.

**Architecture Details**:
- 20+ Protocol Buffer message definitions covering login, game data, inventory, clans, etc.
- `protobuf-decoder` library for parsing unknown/undocumented message formats
- Custom `parse_results()` function recursively parses nested protobuf structures into JSON
- Message types include: MajorLoginRes, GameData, PlayerInfo, Inventory, Clan data

**Pros**: Type-safe message handling; efficient binary serialization; supports complex nested structures.

**Cons**: Requires maintaining generated files; schema changes break compatibility.

## Authentication & Session Management

**Problem**: Need to authenticate users and maintain game sessions.

**Solution**: JWT-based authentication with custom token generation and account credential storage.

**Architecture Details**:
- JWT tokens generated and validated using `PyJWT` library
- Account credentials stored in `bot.txt` as JSON (format: `{uid: token}`)
- Login flow uses `MajorLoginRes` protobuf message containing JWT, encryption keys, and timestamps
- `utils.py` contains `parse_my_message()` for extracting auth tokens from login responses

**Pros**: Industry-standard JWT format; stateless authentication.

**Cons**: Credentials stored in plaintext file; no secure credential management.

## Bot Automation Framework

**Problem**: Need to automate repetitive game tasks and maintain persistent bot operation.

**Solution**: Multi-threaded bot controller with watchdog process for auto-restart and DNS management.

**Architecture Details**:
- Main bot logic in `app.py` with global state variables (`tempid`, `sent_inv`, `start_par`)
- Watchdog script (`son.py`) monitors bot processes and auto-restarts on crashes
- DNS configuration management for network reliability (sets to 8.8.8.8)
- Logging framework writes to both `bot_activity.log` and stdout
- Threading for concurrent operations

**Pros**: Self-healing architecture; comprehensive logging; handles network failures.

**Cons**: Global state makes code harder to test; watchdog adds deployment complexity.

## Data Processing Pipeline

**Problem**: Need to convert between hex strings, binary data, protobuf messages, and JSON.

**Solution**: Utility functions chain together conversions with intermediate format transformations.

**Architecture Details**:
- `important_zitado.py` provides hex→protobuf→JSON conversion pipeline
- `zitado_get_proto()` parses arbitrary hex data into JSON structures
- Varint encoding functions for protocol buffer wire format
- `dec_to_hex()` converts decimal to padded hex strings
- `encrypt_packet()` chains hex→binary→encrypted→hex transformations

**Pros**: Modular conversion functions; handles various data formats; reusable utilities.

**Cons**: Multiple conversion steps add overhead; error handling could be more robust.

# External Dependencies

## Third-Party Libraries

- **PyJWT**: JWT token generation and validation for authentication
- **pycryptodome**: AES encryption/decryption for secure packet transmission
- **protobuf**: Protocol Buffer message serialization/deserialization
- **protobuf-decoder**: Dynamic parsing of unknown protobuf message structures
- **requests/httpx**: HTTP client for API calls (though not heavily used in current code)
- **psutil**: System process monitoring for watchdog functionality
- **urllib3**: HTTP connection pooling and management

## Game Server Infrastructure

- **Free Fire Bangladesh (BD) Game Servers**: Primary backend servers that the bot connects to
  - Server URLs:
    - Login: `clientbp.common.ggbluefox.com`
    - Major Login: `loginbp.ggblueshark.com`
  - Custom TCP-based binary protocol
  - Protocol Buffer message format with region code "BD"
  - AES-encrypted packet layer
  - JWT-based authentication
  - API Endpoints:
    - Likes: `lkeprj1.vercel.app/like?uid={uid}&server=bd`
    - Player Info: `info-murex.vercel.app/{uid}`
    - Visits: `visit-jet.vercel.app/visit/{uid}`

## Deployment Platform

- **Replit**: Deployed on Replit for persistent long-running bot processes (migrated from Vercel on 2025-11-12)
  - Python 3.11 environment with all dependencies installed
  - Workflow configured to run `python app.py` continuously
  - Console-based output for monitoring bot activity
  - Auto-restart mechanism for handling failures
  - Previous Vercel deployment removed (serverless not suitable for persistent socket connections)

## Development Tools

- **Google Protocol Buffers Compiler**: Generates Python code from `.proto` definitions (though .proto source files not included in repository)