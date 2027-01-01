# bge-reranker + Bruno

Five [Bruno](https://www.usebruno.com/) requests that show what a reranker does: it reads a question and a chunk of text together, and returns one score that says how well the chunk answers the question.

Everything runs on your own machine. No API key, no cloud, no GPU.

This is the second half of a small RAG search. The first half, the embedding model, has its own collection: [bge-small-bruno](https://github.com/zakariahere/bge-small-bruno).

**Contents:** [What is a reranker?](#what-is-a-reranker) · [What you need](#what-you-need) · [Start the server](#start-the-server) · [Open the collection](#open-the-collection) · [The requests](#the-requests) · [Reading the scores](#reading-the-scores) · [Without Bruno](#without-bruno) · [Things to try](#things-to-try) · [Troubleshooting](#troubleshooting) · [Read more](#read-more)

## What is a reranker?

A vector search turns every text into numbers **separately**, then compares the numbers. The chunks are embedded before anybody asks a question, so the model never sees the question and the chunk side by side.

A reranker does see them side by side. Both texts go into the model as one input:

```
<s> How long do I have to send something back? </s> Refunds are accepted within 30 days of purchase. </s>
```

Every word of the question can look at every word of the chunk, and one number comes out. This kind of model is called a **cross-encoder**.

| | Embedding model | Reranker |
|---|---|---|
| **Reads** | One text at a time | The question and the chunk together |
| **Returns** | A vector (384 numbers for bge-small) | One score |
| **Can be computed in advance** | Yes, once per chunk | No, the score depends on the question |
| **Good for** | Searching the whole index | Sorting the few chunks the search found |

So you use both: the search brings back about 20 candidates, and the reranker keeps the best 3.

```
question ──> vector search over every chunk ──> 20 candidates ──> reranker ──> best 3 ──> LLM
```

## What you need

- [Bruno](https://www.usebruno.com/downloads)
- [llama.cpp](https://github.com/ggml-org/llama.cpp), for `llama-server`
- The model: `bge-reranker-v2-m3-Q8_0.gguf` (606 MB), from [gpustack on Hugging Face](https://huggingface.co/gpustack/bge-reranker-v2-m3-GGUF). It's a GGUF conversion of [BAAI/bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3).

Download the model with:

```
curl -L --fail -o bge-reranker-v2-m3-Q8_0.gguf https://huggingface.co/gpustack/bge-reranker-v2-m3-GGUF/resolve/main/bge-reranker-v2-m3-Q8_0.gguf
```

In Windows PowerShell 5, write `curl.exe` instead of `curl`.

## Start the server

```
llama-server -m PATH/TO/bge-reranker-v2-m3-Q8_0.gguf --alias bge-reranker --rerank --device none --host 127.0.0.1 --port 8087
```

| Option | What it does |
|---|---|
| `-m` | Path to the model file, in GGUF format |
| `--alias bge-reranker` | A short name for the model, used in API calls |
| `--rerank` | Turns on the rerank endpoint. Without it, the server refuses rerank requests |
| `--device none` | Runs on the CPU only |
| `--host 127.0.0.1` | Only accepts connections from your own machine |
| `--port 8087` | The port the server listens on |

It's ready when the log says `model loaded`.

## Open the collection

```
git clone https://github.com/zakariahere/bge-reranker-bruno.git
```

In Bruno, choose **Open Collection** and pick the cloned folder. If you use another port, change the `baseUrl` collection variable.

## The requests

| Request | Endpoint | What it shows |
|---|---|---|
| **1 Health** | `GET /health` | The server is up |
| **2 List models** | `GET /v1/models` | Which model is loaded |
| **3 Tokenize** | `POST /tokenize` | How the question is cut into tokens |
| **4 Rerank chunks** | `POST /v1/rerank` | Three chunks scored against one question |
| **5 One missing word** | `POST /v1/rerank` | How one word changes the winner |

The chunks come from a small support page that was cut every 15 words. That's why some of them start or stop in the middle of a sentence, and it matters in request 5.

### 1 Health

Returns `{"status":"ok"}` once the model is loaded.

### 2 List models

Look at `meta` in the response:

| Field | Value | Meaning |
|---|---|---|
| `n_params` | 567,753,729 | About 568 million parameters |
| `n_ctx_train` | 8192 | The longest input the model was made for, in tokens |
| `n_embd` | 1024 | The size of its internal vectors. You never receive them, only the score |
| `ftype` | Q8_0 | Weights quantized to 8 bits |

### 3 Tokenize

`How long do I have to send something back?` becomes 12 tokens:

| Token | `<s>` | `How` | `long` | `do` | `I` | `have` | `to` | `send` | `something` | `back` | `?` | `</s>` |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **ID** | 0 | 11249 | 4989 | 54 | 87 | 765 | 47 | 25379 | 9844 | 4420 | 32 | 2 |

- `<s>` and `</s>` are added for you. They do the job of `[CLS]` and `[SEP]` in BERT models like bge-small. The names change because this model is built on XLM-RoBERTa.
- When you rerank, the server adds three of them: `<s> question </s> chunk </s>`. The one in the middle tells the model where the question stops and the chunk starts.

### 4 Rerank chunks

One question, three chunks:

```json
{
  "model": "bge-reranker",
  "query": "How long do I have to send something back?",
  "documents": [
    "method. The item must be unused and in its original box. Standard delivery takes 3",
    "Refunds are accepted within 30 days of purchase. Refunds are paid to the original payment",
    "link by email when the parcel leaves our warehouse. Passwords must contain at least 12"
  ]
}
```

The response, with the best chunk first:

```json
{
  "model": "bge-reranker",
  "object": "list",
  "usage": { "prompt_tokens": 97, "total_tokens": 97 },
  "results": [
    { "index": 1, "relevance_score": -1.5056841373443604 },
    { "index": 0, "relevance_score": -4.0590105056762695 },
    { "index": 2, "relevance_score": -9.12240982055664 }
  ]
}
```

`index` is the position of the chunk in the `documents` you sent, **starting from 0**. The text isn't sent back, so you use `index` to find it again: `index: 1` is the second chunk, "within 30 days".

Open the **Tests** tab after sending. The test script puts the scores and the chunks back together for you:

```
#1  -1.51  "Refunds are accepted within 30 days of purchase. Refunds are paid to the original payment"
#2  -4.06  "method. The item must be unused and in its original box. Standard delivery takes 3"
#3  -9.12  "link by email when the parcel leaves our warehouse. Passwords must contain at least 12"
```

On the same question, bge-small puts the first two the other way around: 0.740 for the box and 0.732 for the 30 days. The reranker repairs that one.

A green test only means that a score came back, not that the chunk is a good answer.

### 5 One missing word

Now the question is `Can I return an item I already used?`, and the answer is in the chunk that says "must be unused". The request sends that chunk twice, as it is and with `Refunds:` in front:

| Chunk | Score |
|---|---|
| **Refunds:** method. The item must be unused and in its original box. Standard delivery takes 3 | **-1.83** |
| Refunds are accepted within 30 days of purchase. Refunds are paid to the original payment | -3.91 |
| method. The item must be unused and in its original box. Standard delivery takes 3 | -7.38 |

Without the extra word, the right chunk loses to one that doesn't answer the question. Nothing in it says that it's about returns: when the page was cut, that word stayed in the chunk before. The reranker can't know, it only reads what you send.

So a reranker rewards chunks that make sense alone. If your documents have section titles, keep the title with each chunk.

## Reading the scores

- **They aren't percentages or cosines.** They can be negative or above 1, and they have no fixed limits. Higher is better.
- **Compare them within one question.** Don't put a rerank score next to a cosine similarity, they don't measure the same thing.
- **They move by a few hundredths** depending on which chunks you send together. Trust the order and the big gaps, not the second decimal.
- **You can bring them between 0 and 1** with a sigmoid, `1 / (1 + e^-score)`. The order stays the same:

| Score | -1.51 | -4.06 | -9.12 |
|---|---|---|---|
| **Sigmoid** | 0.181 | 0.017 | 0.0001 |

The best chunk only gets 0.181, and it does contain the answer. So don't pick a cut-off like "above 0.5" without testing it on your own questions.

## Without Bruno

With curl:

```bash
curl http://127.0.0.1:8087/v1/rerank -H "Content-Type: application/json" -d '{
  "query": "How long do I have to send something back?",
  "documents": [
    "The item must be unused and in its original box.",
    "Refunds are accepted within 30 days of purchase."
  ]
}'
```

In Python, with `httpx`:

```python
import httpx


def rerank(question, chunks, k=3):
    body = {"model": "bge-reranker", "query": question, "documents": chunks}
    response = httpx.post("http://127.0.0.1:8087/v1/rerank", json=body, timeout=30)
    response.raise_for_status()
    scored = [
        (result["relevance_score"], chunks[result["index"]])
        for result in response.json()["results"]
    ]
    return sorted(scored, reverse=True)[:k]


for score, chunk in rerank(
    "How long do I have to send something back?",
    [
        "The item must be unused and in its original box.",
        "Refunds are accepted within 30 days of purchase.",
    ],
):
    print(f"{score:.2f}  {chunk}")
```

## Things to try

- **Keep only the best.** Add `"top_n": 1` to the body of request 4, and only the first result comes back.
- **Ask something the chunks can't answer**, like "What is the capital of Japan?". You still get a first place, because a reranker sorts, it doesn't refuse. Look at the scores: they're all around -10.
- **Ask in another language.** The model is multilingual, so try request 4 with "Combien de temps ai-je pour renvoyer un article ?". When I did, the box won again, -3.86 against -3.93. Multilingual doesn't mean equally good everywhere, so test with your own questions.
- **Use your own chunks.** Take a page you know, cut it, and look for the chunks that don't make sense alone.

## Troubleshooting

**`input (853 tokens) is too large to process. increase the physical batch size (current batch size: 512)`**

The question and one chunk together are over 512 tokens. That's the server's default, not the limit of the model. Add `-b 2048 -ub 2048` to the command to accept up to 2048 tokens:

```
llama-server -m PATH/TO/bge-reranker-v2-m3-Q8_0.gguf --alias bge-reranker --rerank --device none -b 2048 -ub 2048 --host 127.0.0.1 --port 8087
```

**`This server does not support reranking. Start it with --reranking`**

You're talking to a server that was started without `--rerank`, often the embedding one. Check the port in `baseUrl`.

**`Pooling type 'rank' does not produce embeddings`**

The other way around: you asked the reranker for embeddings. You need two models and two servers, for example [bge-small on port 8086](https://github.com/zakariahere/bge-small-bruno) and the reranker on 8087.

**It's slow**

Each pair goes through the whole model, so the time grows with the number of chunks. On my CPU, 5 short chunks take 182 ms and 20 take 535 ms. Send fewer candidates, or remove `--device none` if your build of llama.cpp supports your GPU.

## Read more

- [[CLS] and [SEP]: the two tokens you never typed](https://blog.zakaria.lu/cls-and-sep-the-two-tokens-you-never-typed)
- [Naive RAG: the closest chunk can still be wrong](https://blog.zakaria.lu/naive-rag-the-closest-chunk-can-still-be-wrong)
- [Chunking for RAG: where do you cut?](https://blog.zakaria.lu/chunking-for-rag-where-do-you-cut)
