# Request Lifecycle: From User Input to AI Agent Response

This document traces the complete data flow of a single request through VoltAgent, from initial user input (voice or text) through to the final AI agent response.

## Overview

The lifecycle can be broken down into these main stages:

1. **Input Reception** - Voice/Text message arrives
2. **Server/API Layer** - Request routing and validation
3. **Agent Processing** - Core agent logic execution
4. **Memory & Context Loading** - Conversation history retrieval
5. **Message Preparation** - System messages, context, and input assembly
6. **LLM Generation** - AI model inference
7. **Response Streaming** - Real-time response delivery
8. **Memory Persistence** - Debounced message saving

---

## Stage 1: Input Reception

### Text Input
Text messages arrive through various channels:
- **HTTP API endpoints** (`/agents/:id/chat`, `/agents/:id/stream`, `/agents/:id/text`)
- **Webhooks** (e.g., WhatsApp, Slack)
- **Direct SDK calls** (`agent.streamText()` or `agent.generateText()`)

**Example: Next.js API Route**
```typescript
// examples/next-js-chatbot-starter-template/app/api/chat/route.ts
const body: ChatRequest = await req.json();
const { messages, conversationId = "default", userId = "user-1" } = body;

const result = await chatbotAgent.streamText(messages, {
  userId,
  conversationId,
});
```

### Voice Input
Voice input is handled by the `@voltagent/voice` package:

```typescript
// packages/voice/src/providers/openai/index.ts
async listen(audio: NodeJS.ReadableStream): Promise<string> {
  // Convert audio stream to buffer
  const audioBuffer = Buffer.concat(chunks);
  
  // Transcribe using OpenAI Whisper
  const response = await this.client.audio.transcriptions.create({
    model: this.speechModel, // "gpt-4o-mini-transcribe"
    file: file,
  });
  
  return response.text; // Returns transcribed text
}
```

**Flow:**
1. Audio stream received → `VoiceProvider.listen()`
2. Audio converted to buffer/File format
3. Sent to speech-to-text API (OpenAI Whisper, ElevenLabs, etc.)
4. **Transcribed text is returned** and treated as regular text input

---

## Stage 2: Server/API Layer

### Request Handling

**Entry Points:**
- `packages/server-core/src/handlers/agent.handlers.ts`
  - `handleStreamText()` - Raw fullStream SSE
  - `handleChatStream()` - UI Message Stream (AI SDK compatible)
  - `handleGenerateText()` - Non-streaming generation

**Example: Chat Stream Handler**
```typescript
// packages/server-core/src/handlers/agent.handlers.ts:213
export async function handleChatStream(
  agentId: string,
  body: any,
  deps: ServerProviderDeps,
  logger: Logger,
  signal?: AbortSignal,
): Promise<Response> {
  // 1. Get agent from registry
  const agent = deps.agentRegistry.getAgent(agentId);
  
  // 2. Extract input and options
  const { input } = body;
  const options = processAgentOptions(body, signal);
  
  // 3. Call agent.streamText()
  const result = await agent.streamText(input, options);
  
  // 4. Return AI SDK-compatible UI Message Stream
  return result.toUIMessageStreamResponse({
    originalMessages,
    generateMessageId: generateId,
  });
}
```

**Key Operations:**
- Agent lookup from registry
- Request validation
- Options processing (userId, conversationId, contextLimit, etc.)
- AbortSignal setup for cancellation

---

## Stage 3: Agent Processing - streamText()

### Operation Context Creation

```typescript
// packages/core/src/agent/agent.ts:905
async streamText(
  input: string | UIMessage[] | BaseMessage[],
  options?: StreamTextOptions,
): Promise<StreamTextResultWithContext> {
  // 1. Create operation context (trace, logger, userId, conversationId)
  const oc = this.createOperationContext(input, options);
  
  // 2. Create conversation buffer (merges tool calls/results)
  const buffer = this.getConversationBuffer(oc);
  
  // 3. Create memory persist queue (debounced writes)
  const persistQueue = this.getMemoryPersistQueue(oc);
  
  // 4. Execute input guardrails (if configured)
  effectiveInput = await executeInputGuardrails(input, oc, guardrailSet.input);
  
  // 5. Prepare execution (messages, model, tools)
  const { messages, uiMessages, model, tools, maxSteps } = 
    await this.prepareExecution(effectiveInput, oc, options);
}
```

**OperationContext** contains:
- `operationId` - Unique request ID
- `userId` & `conversationId` - User/conversation identifiers
- `traceContext` - OpenTelemetry tracing
- `logger` - Contextual logger
- `abortController` - Cancellation support
- `context` - User-managed context map
- `systemContext` - Internal system state

---

## Stage 4: Memory & Context Loading

### prepareExecution() → prepareMessages()

```typescript
// packages/core/src/agent/agent.ts:2258
private async prepareExecution(
  input: string | UIMessage[] | BaseMessage[],
  oc: OperationContext,
  options?: BaseGenerationOptions,
): Promise<{ messages, uiMessages, model, tools, maxSteps }> {
  // 1. Prepare messages (system + memory + input)
  const buffer = this.getConversationBuffer(oc);
  const uiMessages = await this.prepareMessages(input, oc, options, buffer);
  
  // 2. Convert UIMessages to ModelMessages for LLM
  let messages = await convertToModelMessages(uiMessages);
  
  // 3. Resolve model and tools
  const model = await this.resolveModel(this.model, oc);
  const tools = await this.prepareTools(adHocTools, oc, maxSteps, options);
  
  return { messages, uiMessages, model, tools, maxSteps };
}
```

### prepareMessages() - Message Assembly

```typescript
// packages/core/src/agent/agent.ts:2867
private async prepareMessages(
  input: string | UIMessage[] | BaseMessage[],
  oc: OperationContext,
  options: BaseGenerationOptions | undefined,
  buffer: ConversationBuffer,
): Promise<UIMessage[]> {
  const messages: UIMessage[] = [];
  
  // 1. Get system message (instructions + retriever + working memory)
  const systemMessage = await this.getSystemMessage(input, oc, options);
  messages.push(...convertModelMessagesToUIMessages([systemMessage]));
  
  // 2. Load conversation history from memory (if userId/conversationId provided)
  if (options?.userId && options.conversationId) {
    const useSemanticSearch = options?.semanticMemory?.enabled ?? 
      this.hasSemanticSearchSupport();
    
    if (useSemanticSearch) {
      // Semantic search: Find relevant messages by similarity
      const memMessages = await this.memoryManager.getMessages(
        oc, oc.userId, oc.conversationId, options?.contextLimit,
        { useSemanticSearch: true, currentQuery, ... }
      );
      buffer.ingestUIMessages(memMessages, true);
      messages.push(...memMessages);
    } else {
      // Regular context: Get last N messages
      const result = await this.memoryManager.prepareConversationContext(
        oc, inputForMemory, oc.userId, oc.conversationId, options?.contextLimit
      );
      buffer.ingestUIMessages(result.messages, true);
      messages.push(...result.messages);
    }
  }
  
  // 3. Add current user input
  if (typeof input === "string") {
    messages.push({
      id: randomUUID(),
      role: "user",
      parts: [{ type: "text", text: input }],
    });
  } else {
    messages.push(...input); // Already UIMessages
  }
  
  // 4. Apply summarization (if enabled)
  const summarizedMessages = await applySummarization({
    messages: sanitizedMessages,
    operationContext: oc,
    summarization: this.summarization,
    agent: this,
  });
  
  // 5. Allow hooks to modify messages
  if (hooks.onPrepareMessages) {
    return await hooks.onPrepareMessages({ messages: summarizedMessages, ... });
  }
  
  return summarizedMessages;
}
```

### Memory Loading Details

**MemoryManager.prepareConversationContext()**
```typescript
// packages/core/src/memory/manager/memory-manager.ts:442
async prepareConversationContext(
  context: OperationContext,
  input: string | UIMessage[],
  userId?: string,
  conversationIdParam?: string,
  contextLimit = 10,
): Promise<{ messages: UIMessage[]; conversationId: string }> {
  const conversationId = conversationIdParam || randomUUID();
  
  if (!this.conversationMemory || !userId) {
    return { messages: [], conversationId };
  }
  
  // Load messages from memory (returns UIMessages directly)
  messages = await this.conversationMemory.getMessages(
    userId, conversationId, { limit: contextLimit }, context
  );
  
  // Queue background save of current input (non-blocking)
  this.handleSequentialBackgroundOperations(context, input, userId, conversationId);
  
  return { messages, conversationId };
}
```

**Key Points:**
- Memory returns `UIMessage[]` directly (no conversion needed)
- Background queue saves current input asynchronously
- Semantic search available if vector support enabled
- Context limit controls how many historical messages are loaded

---

## Stage 5: System Message Assembly

### getSystemMessage()

```typescript
// packages/core/src/agent/agent.ts:3110
private async getSystemMessage(
  input: string | UIMessage[] | BaseMessage[],
  oc: OperationContext,
  options?: BaseGenerationOptions,
): Promise<BaseMessage | BaseMessage[]> {
  // 1. Resolve dynamic instructions (supports VoltOps prompts)
  const resolvedInstructions = await this.resolveValue(
    this.instructions, oc, dynamicValueOptions
  );
  
  // 2. Get retriever context (if retriever configured)
  let retrieverContext: string | null = null;
  if (this.retriever && input) {
    retrieverContext = await this.getRetrieverContext(input, oc);
  }
  
  // 3. Get working memory instructions (if working memory enabled)
  let workingMemoryContext: string | null = null;
  if (this.hasWorkingMemorySupport() && options?.conversationId) {
    const workingMemoryInstructions = await memory.getWorkingMemoryInstructions({
      conversationId: options.conversationId,
      userId: options.userId,
    });
    workingMemoryContext = `\n\n${workingMemoryInstructions}`;
  }
  
  // 4. Combine: instructions + retriever context + working memory
  const content = await this.enrichInstructions(
    baseContent, retrieverContext, workingMemoryContext, oc
  );
  
  return { role: "system", content };
}
```

**System Message Contains:**
- Agent instructions (static or dynamic from VoltOps)
- Retriever context (relevant documents/chunks)
- Working memory (structured data about the conversation)

---

## Stage 6: LLM Generation

### AI SDK streamText() Call

```typescript
// packages/core/src/agent/agent.ts:1081
const result = streamText({
  model,                    // Resolved language model
  messages,                 // System + history + input (BaseMessage[])
  tools,                    // Available tools for the agent
  temperature: this.temperature,
  maxOutputTokens: this.maxOutputTokens,
  maxRetries: 3,
  stopWhen: stepCountIs(maxSteps),
  abortSignal: oc.abortController.signal,
  onStepFinish: this.createStepHandler(oc, options),
  onError: async (errorData) => { /* error handling */ },
  onFinish: async (finalResult) => {
    // Finalize spans, persist memory, call hooks
    await persistQueue.flush(buffer, oc);
    await this.getMergedHooks(options).onEnd?.({ ... });
  },
});
```

**What Happens:**
1. Messages sent to AI provider (OpenAI, Anthropic, etc.)
2. Model generates response tokens (streaming)
3. Tool calls may be executed (if model requests tools)
4. Multiple steps possible (tool → result → text → tool → ...)
5. `onStepFinish` handler processes each step
6. `onFinish` called when generation completes

### Tool Execution Flow

When the model calls a tool:
1. Tool call detected in stream
2. `onStepFinish` handler executes tool
3. Tool result added to conversation
4. Model continues with tool result context
5. Process repeats until `maxSteps` or model finishes

---

## Stage 7: Response Streaming

### Stream Processing

```typescript
// packages/core/src/agent/agent.ts:1341
const createBaseFullStream = (): AsyncIterable<VoltAgentTextStreamPart> => {
  // Wrap AI SDK stream with abort handling
  return wrapWithAbortHandling(result.fullStream);
};

// For subagents, merge parent + subagent streams
if (agent.subAgentManager.hasSubAgents()) {
  return createMergedFullStream(); // Merges parent + subagent outputs
}

return createBaseFullStream();
```

### Stream Types

**1. fullStream** - Raw VoltAgent stream parts
```typescript
type VoltAgentTextStreamPart = 
  | { type: "text-delta"; textDelta: string }
  | { type: "tool-call"; toolCallId: string; ... }
  | { type: "tool-result"; toolCallId: string; ... }
  | { type: "finish"; finishReason: string; ... }
```

**2. textStream** - Text-only stream
```typescript
AsyncIterableStream<string> // Just text deltas
```

**3. toUIMessageStream()** - AI SDK UI Message format
```typescript
AsyncIterable<UIMessageStreamPart>
// Compatible with AI SDK's useChat hook
```

### Response Conversion

**Server Handler:**
```typescript
// packages/server-core/src/handlers/agent.handlers.ts:317
const result = await agent.streamText(input, options);

return result.toUIMessageStreamResponse({
  originalMessages,
  generateMessageId: generateId,
  sendReasoning: true,
  sendSources: true,
  consumeSseStream: async ({ stream }) => {
    // Optional: Persist stream for resumable streaming
    if (resumableStreamEnabled) {
      activeStreamId = await resumableStreamAdapter.createStream({
        conversationId, agentId, userId, stream
      });
    }
  },
  onFinish: async () => {
    // Clear active stream
    await resumableStreamAdapter.clearActiveStream({ ... });
  },
});
```

**Response Format:**
- Server-Sent Events (SSE)
- `Content-Type: text/event-stream`
- Each chunk: `data: {JSON}\n\n`
- Compatible with AI SDK's `useChat()` hook

---

## Stage 8: Memory Persistence

### ConversationBuffer

The `ConversationBuffer` merges tool calls and results into complete messages:

```typescript
// packages/core/src/agent/conversation-buffer.ts:18
export class ConversationBuffer {
  private messages: UIMessage[] = [];
  
  // Merges tool call → tool result → text into single assistant message
  addModelMessages(modelMessages: ModelMessage[], source: MessageSource): void {
    // Handles assistant messages with tool calls
    // Merges tool results into existing tool call parts
    // Combines multiple assistant messages into one
  }
  
  // Returns messages that haven't been persisted yet
  drainPendingMessages(): UIMessage[] {
    return this.messages.filter(msg => !msg.saved);
  }
}
```

**Example Flow:**
1. Model generates tool call → `buffer.addModelMessages([toolCall])`
2. Tool executes → `buffer.addModelMessages([toolResult])`
3. Model generates text → `buffer.addModelMessages([text])`
4. Buffer merges all into single assistant message with 3 parts:
   - `tool-getWeather` (call + result)
   - `text` (response)

### MemoryPersistQueue

Debounced persistence to avoid excessive writes:

```typescript
// packages/core/src/agent/memory-persist-queue.ts:29
export class MemoryPersistQueue {
  private readonly debounceMs: number = 200; // Default 200ms debounce
  
  scheduleSave(buffer: ConversationBuffer, oc: OperationContext): void {
    // Schedules debounced save
    // Multiple calls within debounce window = single save
  }
  
  async flush(buffer: ConversationBuffer, oc: OperationContext): Promise<void> {
    // Immediate flush (used on completion)
    const pending = buffer.drainPendingMessages();
    for (const message of pending) {
      await this.memoryManager.saveMessage(oc, message, userId, conversationId);
    }
  }
}
```

**Persistence Flow:**
1. During streaming: `persistQueue.scheduleSave(buffer, oc)` (debounced)
2. On completion: `persistQueue.flush(buffer, oc)` (immediate)
3. Messages saved to memory backend (PostgreSQL, LibSQL, Supabase, etc.)
4. Saved messages marked with `saved: true` in buffer

---

## Complete Flow Diagram

```
User Input (Voice/Text)
    ↓
[Voice Provider] → Transcribe → Text
    ↓
HTTP API / SDK Call
    ↓
Server Handler (handleChatStream/handleStreamText)
    ↓
Agent.streamText()
    ↓
createOperationContext() → { userId, conversationId, traceContext, ... }
    ↓
prepareExecution()
    ↓
prepareMessages()
    ├─→ getSystemMessage() → { instructions + retriever + working memory }
    ├─→ MemoryManager.prepareConversationContext() → Load history
    └─→ Add current input
    ↓
convertToModelMessages() → BaseMessage[] for LLM
    ↓
AI SDK streamText({ model, messages, tools, ... })
    ↓
[LLM Provider] → Streaming tokens
    ├─→ Text deltas
    ├─→ Tool calls (if any)
    └─→ Tool results (if any)
    ↓
ConversationBuffer.addModelMessages() → Merge tool calls/results
    ↓
Stream to client (SSE)
    ├─→ fullStream (raw parts)
    ├─→ textStream (text only)
    └─→ toUIMessageStream() (AI SDK format)
    ↓
onFinish() callback
    ├─→ MemoryPersistQueue.flush() → Save to memory
    ├─→ Call hooks (onEnd)
    └─→ Finalize OpenTelemetry spans
    ↓
Response complete
```

---

## Key Components Summary

| Component | Purpose | Location |
|-----------|---------|----------|
| **VoiceProvider** | Speech-to-text conversion | `packages/voice/src/providers/` |
| **Server Handlers** | Request routing & validation | `packages/server-core/src/handlers/` |
| **Agent** | Core agent logic | `packages/core/src/agent/agent.ts` |
| **MemoryManager** | Conversation history loading | `packages/core/src/memory/manager/` |
| **ConversationBuffer** | Tool call/result merging | `packages/core/src/agent/conversation-buffer.ts` |
| **MemoryPersistQueue** | Debounced message persistence | `packages/core/src/agent/memory-persist-queue.ts` |
| **OperationContext** | Request-scoped context | `packages/core/src/agent/types.ts` |

---

## Observability

Throughout the lifecycle, OpenTelemetry spans track:
- **Root span**: Entire request lifecycle
- **Memory read span**: Conversation history loading
- **LLM span**: Model inference calls
- **Tool execution spans**: Individual tool calls
- **Memory write span**: Message persistence

All spans include:
- User ID, conversation ID, agent ID
- Message counts, token usage
- Model name, temperature, max tokens
- Finish reason, errors (if any)

---

## Error Handling

Errors can occur at multiple stages:
1. **Input validation** → 400 Bad Request
2. **Agent not found** → 404 Not Found
3. **Memory load failure** → Logged, continues with empty context
4. **LLM API error** → Propagated to `onError` handler
5. **Tool execution error** → Logged, tool result contains error
6. **Memory persistence error** → Logged, non-fatal (background operation)

All errors are:
- Logged with context (userId, conversationId, operationId)
- Tracked in OpenTelemetry spans
- Propagated to client (for streaming errors, sent as error events)

---

## Performance Optimizations

1. **Background Memory Operations**: Input saving queued, doesn't block request
2. **Debounced Persistence**: Multiple saves within 200ms = single write
3. **Semantic Search**: Vector search for relevant context (not just last N messages)
4. **Streaming**: Response starts before generation completes
5. **Resumable Streams**: Stream can be resumed if connection drops

---

This lifecycle ensures:
- ✅ Conversation continuity (memory loading)
- ✅ Real-time responses (streaming)
- ✅ Tool execution support
- ✅ Observability (OpenTelemetry)
- ✅ Error resilience
- ✅ Efficient persistence (debouncing)
