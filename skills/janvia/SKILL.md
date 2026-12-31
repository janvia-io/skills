---
name: janvia
description: Add AI image and video generation to a project through the Janvia API (GPT Image, Nano Banana, Midjourney, Seedance, Kling, MiniMax H3 and more behind one endpoint). Use when the user mentions Janvia, janvia.io or JANVIA_API_KEY, asks to generate or edit images or videos through it, or when code that already calls Janvia needs changing or debugging.
---

# Janvia

One HTTP API runs image, video and audio models. Submit a task, get its ID at once, collect the files when it finishes. There is no SDK to install: use plain HTTPS from the server.

Janvia is not OpenAI-compatible. `/v1/images/generations` does not exist, so don't point an OpenAI SDK at it.

## Before writing code

1. **Read the project first.** Note its language and framework, how it runs background work, where it stores files, and how it keeps secrets. Build on those rather than adding new ones.
2. **Look up the model, don't recall it.** Model IDs, parameters and prices change.
   - https://janvia.io/llms.txt lists the models on sale with starting prices.
   - `https://janvia.io/models/<model-id>.md` gives one model's input fields, allowed values, routes and prices.
   - Don't read `GET /v1/models` into your context: it is over 150 KB. It suits code that needs the catalog at run time.
3. **Get the key into the environment.** The code reads `JANVIA_API_KEY`. If it isn't set, ask the user to create a key at https://janvia.io/settings/apikeys, add balance at https://janvia.io/pricing, and put the key in the project's env file or secret store themselves. Don't ask for it in chat, print it or commit it. Add the variable name to `.env.example` if there is one.

## Real tasks cost money

Before running one, tell the user the model, the settings and the price, and wait for a yes. While developing, use the cheapest settings that prove the code works. A request refused with a 4xx is free, and a task that fails is refunded in full.

To cap what a request may cost, send `"route": { "max_price_usd": 0.05 }`. Some GPT Image routes make 2K and 4K by enlarging a smaller image (`"upscaled": true` on their prices); when the user wants true 2K or 4K, send `"route": { "allow_upscaled": false }`. To cap a whole project, the user can set a spending limit on its key.

## The flow

1. Save a job of your own: its ID, `pending`, and the exact request body. The ID is the `Idempotency-Key`: 1–128 letters, digits or `_ . : -`.
2. `POST /v1/tasks`, then save the returned task ID on the job.
3. Learn the result by callback or by polling.
4. On `completed`, copy the files to the project's own storage. **Janvia deletes them 24 hours after the task finishes**, so never store its URLs as the final result.
5. On `failed`, mark the job failed and undo whatever the project charged its own user.

Don't keep a user's request open while this runs. Images take seconds to a few minutes and video takes minutes. Return your job ID and let the page ask your backend for its status.

### Callback or polling

| The project                                                                                      | Use                                                                                            |
| ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| Is deployed at a known public https URL, or is serverless                                        | `callback_url`, plus a scheduled check that fetches tasks still unfinished in your DB          |
| Is a script, CLI, worker, local development, or a long-running server without a known public URL | Poll every 4 seconds for images, every 10 for video, and pick up pending jobs again at startup |

Callbacks can't reach localhost, so keep polling available for development.

## Server code

TypeScript for Node 18 or later. Port it faithfully to other languages.

```ts
// janvia.ts: server only. Never import this from browser or app code.
import { createHash, createHmac, timingSafeEqual } from 'node:crypto';

const BASE = 'https://janvia.io';

export interface JanviaTask {
  id: string;
  status: 'queued' | 'in_progress' | 'completed' | 'failed';
  output: {
    files: { type: string; url: string; mime_type: string }[];
  } | null;
  error: { code: string; message: string; category?: string } | null;
  cost_usd: number;
}

export class JanviaError extends Error {
  status: number;
  code: string;
  constructor(status: number, code: string, message: string) {
    super(message);
    this.status = status;
    this.code = code;
  }
}

async function request(path: string, init: RequestInit = {}) {
  const response = await fetch(`${BASE}${path}`, {
    ...init,
    headers: {
      ...init.headers,
      Authorization: `Bearer ${process.env.JANVIA_API_KEY}`,
    },
    signal: AbortSignal.timeout(60_000),
  });
  if (response.ok) return (await response.json()) as JanviaTask;
  const error = (await response.json().catch(() => null))?.error;
  throw new JanviaError(
    response.status,
    error?.code ?? 'unknown',
    error?.message ?? `HTTP ${response.status}`
  );
}

/** `jobId` is your own ID for this generation, saved before the call. */
export function submitTask(
  jobId: string,
  body: {
    model: string;
    input: Record<string, unknown>;
    route?: unknown;
    callback_url?: string;
  }
) {
  return request('/v1/tasks', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'Idempotency-Key': jobId },
    body: JSON.stringify(body),
  });
}

export function getTask(taskId: string) {
  return request(`/v1/tasks/${taskId}`);
}

/** Throws only when asking again can't help: a wrong key, an unknown task. */
export async function waitForTask(taskId: string, everyMs = 4000) {
  for (;;) {
    const task = await getTask(taskId).catch((error) => {
      const final =
        error instanceof JanviaError &&
        error.status < 500 &&
        error.status !== 429;
      if (final) throw error;
      return null;
    });
    if (task?.status === 'completed' || task?.status === 'failed') return task;
    await new Promise((resolve) => setTimeout(resolve, everyMs));
  }
}

/** `rawBody` must be the bytes received, before any JSON parsing. */
export function verifyCallback(
  rawBody: string | Buffer,
  signature: string | null | undefined
) {
  const secret = createHash('sha256')
    .update(process.env.JANVIA_API_KEY!)
    .digest('hex');
  const expected = createHmac('sha256', secret).update(rawBody).digest('hex');
  const given = Buffer.from(signature ?? '');
  return (
    given.length === expected.length &&
    timingSafeEqual(given, Buffer.from(expected))
  );
}
```

### Submitting

```ts
const task = await submitTask(job.id, {
  model: 'gpt-image-2',
  input: { prompt: 'a red fox in the snow', resolution: '1K' },
  callback_url: 'https://example.com/api/janvia/callback', // leave out to poll
});
```

- For Gemini Omni 1.2 Flash V2V, supply one 3–10 second HTTPS MP4 in `video_urls` and an editing prompt. Omit duration and aspect ratio. A `source_seconds_limit` price reserves that many seconds, then bills source length only.
- For Seedream 5.5 layer separation, supply one image in `image_urls`, choose 1K or 2K and set `layer_max_images` to 2–100 including the base. Leave `count` at one. The quote reserves the limit and settles on returned files. The `reference_image_usd` fee applies once per reference per generation, once total for splitting one image.
- For Grok Imagine Video 1.5 timed frames use `mode: "keyframes"`, 1–4 HTTPS `image_urls` and matching `keyframe_times` in increasing seconds within the clip. Use 480p or 720p.
- For Seed Audio 1.5 send `text`, optional delivery instructions in `prompt` and a voice description in `voice`.
- Send only fields the model's page lists. An unknown field is refused with 400 `invalid_request`.
- **The submit itself got no answer, a 429 or a 5xx:** send the saved body again with the same `Idempotency-Key`, backing off, for up to about 10 minutes. If an earlier request got through, you receive that task and pay once.
- **The task was created and later `failed`:** a new attempt needs a new `Idempotency-Key`. For 24 hours the old one keeps returning the failed task.
- **Polling returned an error:** that says nothing about the task, which may be running and paid for. Keep the job pending and try again later; don't mark it failed or refund your user.

### Receiving a callback

Janvia POSTs the finished task to `callback_url`, signed in `X-Relay-Signature`. In the handler:

1. Read the raw body and call `verifyCallback(rawBody, header)`. Answer 401 if it fails. The key must be the one that submitted the task.
2. Find the job by the task's `id`. If it is already done, answer 200 and stop, because the same callback can arrive more than once. If no job has that ID yet, answer 404: a fast task can finish before you saved its ID, and Janvia calls again.
3. Answer 2xx within 10 seconds. If copying the files could take longer, save the result and copy them in a background job.

Callbacks that fail are retried for about 2.5 hours and then given up. That is why the scheduled check is needed too.

### Saving the files

A download that fails can be repeated for 24 hours. The task is done and paid for, so retry the download instead of failing the job.

`output.files` can hold several files. Choose the extension from `mime_type`, not from what was requested. The URLs download without a key, so don't show them to other users or log them.

```ts
for (const [index, file] of task.output!.files.entries()) {
  const response = await fetch(file.url);
  if (!response.ok) throw new Error(`Download failed: ${response.status}`);
  await saveToStorage(`${job.id}/${index}`, response, file.mime_type);
}
```

If the project uses S3, R2, GCS, Azure, OSS or COS, Janvia can upload there directly through presigned URLs: https://janvia.io/docs/storage.md

## Input images

`image_urls` takes https URLs or base64 data URLs. For local files or private URLs, upload first and use the `url` in the answer:

```bash
curl https://janvia.io/v1/files -H "Authorization: Bearer $JANVIA_API_KEY" -F "file=@./photo.png"
```

PNG, JPEG or WebP, up to 10 MB. Uploads are deleted after 72 hours. Reference videos and audio can't be uploaded this way: pass their https URLs.

## Errors

### The submit was refused

A real HTTP status with `{ "error": { "code", "message" } }`. No task exists and nothing was charged.

| `code`                                                                                             | What the code should do                                                                                 |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `content_policy_violation`                                                                         | Ask the end user to change the prompt or image; `category` says why. Don't retry as is.                 |
| `invalid_request`, `unsupported_parameters`, `model_not_found`, `native_size_unavailable`          | A bug or a bad option. Check the model's page.                                                          |
| `idempotency_conflict`                                                                             | The same key was sent with a different body. Resend the saved body, or use a new key for a new request. |
| `insufficient_balance`, `key_quota_exceeded`, `unauthorized`, `forbidden`, `account_blocked`       | Alert the project's owner. Show end users a general "try again later", not the message.                 |
| `rate_limited`, `too_many_tasks`, `moderation_unavailable`, `moderation_pending`, `internal_error` | Send the same body again later with the same key.                                                       |

### The task failed

`status` is `failed`, and the task's `error` holds the `code` and `message`. The charge was refunded in full.

| `code`                                                                 | What the code should do                                                                              |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `content_policy_violation`                                             | As above.                                                                                            |
| `invalid_request`                                                      | An input couldn't be used, such as an image URL that doesn't download. The message says which.       |
| `generation_failed`, `no_available_route`, `timeout`, `internal_error` | Janvia already tried the other routes. Submit once more at most, with a new key, then tell the user. |

All codes: https://janvia.io/docs/errors.md

## Before you call it done

- [ ] The key is only in server code, read from the environment, and not in git.
- [ ] Every submit sends an `Idempotency-Key`, and a resend uses the same key and body.
- [ ] The job survives a restart: the task ID is stored, not held in memory.
- [ ] Finished files are copied to the project's storage within 24 hours.
- [ ] Failed tasks show the user an error and undo the project's own charge.
- [ ] Callbacks are verified against the raw body and handled once per task.
- [ ] With the user's approval, one real task ran from start to finish.

## More

Docs, as Markdown: [tasks](https://janvia.io/docs/tasks.md), [callbacks](https://janvia.io/docs/callbacks.md), [routes](https://janvia.io/docs/routes.md), [billing](https://janvia.io/docs/billing.md), [limits](https://janvia.io/docs/limits.md), [storage](https://janvia.io/docs/storage.md). Index: https://janvia.io/llms.txt
