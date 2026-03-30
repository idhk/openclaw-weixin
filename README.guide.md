# Repository Guide

This document is a beginner-friendly guide to the overall architecture of this repository.

If you want installation and operator instructions, read `README.md` first.
If you want to understand how the codebase is organized and what each part does, start here.

## What This Repository Is

This repository contains the source code of the OpenClaw WeChat channel plugin:

- package name: `@tencent-weixin/openclaw-weixin`
- role: connect OpenClaw to WeChat
- transport style: long-poll inbound (`getupdates`) and HTTP outbound (`sendmessage`)

In simple terms:

1. A WeChat user sends a message.
2. This plugin polls the WeChat-side backend for new messages.
3. The plugin converts those messages into OpenClaw channel events.
4. OpenClaw generates a reply.
5. The plugin sends the reply back to WeChat through the backend API.

This repository is only the plugin package. It is not the whole OpenClaw monorepo.

## What Problem It Solves

Without this plugin, OpenClaw does not know how to:

- log in to WeChat
- keep track of WeChat accounts
- poll for new WeChat messages
- map WeChat messages into OpenClaw conversations
- send text or media back to WeChat

This plugin is the adapter layer between OpenClaw and the WeChat-side service.

## High-Level Architecture

You can think about the repository in 6 layers:

1. Plugin entry layer
   This tells OpenClaw that the plugin exists and registers the channel.

2. Channel layer
   This is the core of the plugin. It defines capabilities, login flow, outbound behavior, account resolution, and status handling.

3. Auth and account layer
   This stores account credentials, handles QR login, and manages account-related configuration.

4. Messaging layer
   This turns raw inbound messages into OpenClaw events and turns OpenClaw replies into outbound WeChat messages.

5. API layer
   This talks to the backend HTTP API such as `getupdates`, `sendmessage`, `getconfig`, and upload-related endpoints.

6. Media and storage helpers
   These support file upload, encryption helpers, temp files, sync cursors, and local state.

## The Most Important Files

### `index.ts`

This is the plugin entrypoint.

It does four important things:

- checks host version compatibility
- stores runtime access
- registers the WeChat channel
- registers CLI commands

If you want to understand how OpenClaw first sees this plugin, start here.

### `src/channel.ts`

This is the core file of the repository.

It defines:

- channel metadata
- supported chat types and media support
- account resolution rules
- outbound text and media sending
- login behavior
- status reporting

If you only read one file to understand the plugin, read this one first.

### `src/runtime.ts`

This file manages access to the OpenClaw runtime object.

The plugin sometimes needs the runtime immediately, and sometimes the runtime becomes available slightly later. This file provides a safe place to store and resolve that runtime.

### `src/weixin-cli.ts`

This file defines plugin-specific CLI commands.

It is useful if you want to understand what custom command-line operations the plugin adds on top of the standard OpenClaw channel commands.

## Directory Map

### `src/api/`

This layer talks to the backend HTTP service.

It contains:

- request/response types
- API wrappers
- session-related guards
- config fetching helpers

Read this folder when you want to know what network protocol the plugin uses.

### `src/auth/`

This layer handles identity and account state.

It contains logic for:

- QR login flow
- saved account data
- account lookup
- pairing and access control

Read this folder when you want to know how the plugin logs in and remembers WeChat accounts.

### `src/messaging/`

This layer handles message flow.

It contains logic for:

- inbound message parsing
- outbound sending
- media sending
- slash-command handling
- debug-mode behavior

Read this folder when you want to trace how a conversation moves through the system.

### `src/cdn/`

This layer handles media upload and download support.

It includes:

- CDN URL helpers
- AES helpers
- upload flow helpers
- remote image download helpers

Read this folder when you want to understand how images, files, or videos are sent.

### `src/storage/`

This layer handles local plugin state on disk.

Examples include:

- sync cursors for long-polling
- local state directory resolution

### `src/config/`

This defines plugin configuration schema.

Read this if you want to know what config values the plugin expects.

### `src/monitor/`

This appears to be responsible for background monitoring of the provider side, especially for polling and runtime channel behavior.

## Message Flow For Beginners

Here is the easiest mental model:

### Inbound flow

1. The plugin is registered by OpenClaw through `index.ts`.
2. The channel implementation in `src/channel.ts` starts the WeChat-side monitoring flow.
3. The monitor or inbound logic polls the backend API for new messages.
4. Raw WeChat messages are normalized in the messaging layer.
5. The plugin passes those messages into OpenClaw as channel input.

### Outbound flow

1. OpenClaw decides to reply.
2. `src/channel.ts` decides which account should send the reply.
3. The messaging layer builds the outbound payload.
4. The API layer sends the message to the backend.
5. The backend delivers the message to WeChat.

## Why There Are So Many Layers

For a beginner, the code may look split into many small folders. That is intentional.

Each layer has a different job:

- channel layer: OpenClaw-facing behavior
- auth layer: account and login
- messaging layer: conversation data flow
- api layer: backend protocol
- cdn layer: files and media
- storage layer: local state

This separation makes the plugin easier to debug because you can ask one narrow question at a time:

- Is login broken?
- Is polling broken?
- Is account resolution wrong?
- Is message formatting wrong?
- Is media upload failing?

## A Good Reading Order For Newcomers

If you are new to the repository, use this order:

1. `README.md`
2. `index.ts`
3. `src/channel.ts`
4. `src/runtime.ts`
5. `src/auth/accounts.ts`
6. `src/auth/login-qr.ts`
7. `src/messaging/inbound.ts`
8. `src/messaging/send.ts`
9. `src/api/types.ts`
10. `src/api/api.ts`

That path gives you the highest-level picture first, then the details.

## What To Keep In Mind While Studying This Repo

- This repository was imported from an npm package, so it may not include the full original development setup.
- Some behavior depends on OpenClaw host APIs from `openclaw/plugin-sdk`.
- Runtime verification may require a real OpenClaw environment and a working WeChat backend.
- The code is not a generic chatbot. It is a channel adapter plugin.

## Short Summary

This repository is a bridge between OpenClaw and WeChat.

- `index.ts` registers the plugin
- `src/channel.ts` defines channel behavior
- `src/auth/` handles login and accounts
- `src/messaging/` handles message flow
- `src/api/` talks to the backend
- `src/cdn/` handles media
- `src/storage/` keeps local state

If you want the overall architecture, read this guide.
If you want usage and installation, read `README.md`.
