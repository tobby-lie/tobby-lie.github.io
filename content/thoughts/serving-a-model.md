+++
title = "I rented two GPUs for an evening to learn how to serve LLMs for inference"
date = 2026-12-02
+++

## Motivation

In grad school, I focused on training neural networks for the purposes of my thesis. That centered around training convolutional neural nets on annual bridge deterioration ratings to predict outcomes. Fast forward to 2026 and things have changed quite a lot.

These days, you call LLMs through APIs, build tools around them, and productize. I thought it might be interesting to rent a couple of GPUs, serve a model on them, and understand how to load a model on hardware and run inference.

## What a serving engine does

A language model is just a file of weights, and on its own it does nothing. A serving engine loads those weights into GPU memory and answers requests over HTTP. I used [vLLM](https://docs.vllm.ai) for most of this, and [SGLang](https://www.sglang.io) for one comparison.

Starting vLLM is one line:

```bash
vllm serve Qwen/Qwen3.8-27B --max-model-len 32768
```

That loads the model and limits each request to 32,768 tokens. A token can be thought of as a piece of a word, about three quarters of one in English.

One GPU serves many people at once, and the engine schedules their requests so they all make progress together.

## The setup

I rented one machine with two NVIDIA H100 cards, 80 GB of memory each. The two cards were joined by NVLink, a fast direct link between GPUs.

The model was Qwen3.8-27B, which has about 27 billion weights. It is published at 16 bits per weight, and in two smaller versions that store most of the weights in 8 bits or 4. I ran all three. Until I say otherwise, every test uses the 16-bit version on one GPU.

## Prefill and decode: reading the prompt, then writing the answer

Every request has two phases, and they stress the GPU in different ways.

The first phase reads the prompt. All the prompt tokens go through the model together in one pass. This is called prefill. A longer prompt means more arithmetic, so the limit is how much raw compute the GPU has. Prefill decides how long you wait before the answer starts, which is called time to first token.

The second phase writes the answer, one token at a time. This is called decode. Each new token is its own pass through the model. That pass does the arithmetic for a single token, and it still has to read every weight out of GPU memory to do it. With one request or a small batch, the limit on decode is how fast the GPU can read its own memory. Decode decides the gap between tokens as the answer streams out.

To understand and observe the two phases, I sent one request at a time, first with a short prompt and then with one four times longer:

| Prompt | Wait for the first token | Gap between tokens |
| --- | --- | --- |
| 1,024 tokens | 94 ms | 20.2 ms |
| 4,096 tokens | 343 ms | 20.2 ms |

The wait for the first token grew 3.7 times, and the gap between tokens did not change.

The gap also fits the memory explanation. The 16-bit weights are 51 GiB, and reading them once every 20.2 ms works out to about 2.7 TB per second. NVIDIA [rates this card's memory](https://www.nvidia.com/en-us/data-center/h100/) at 3.35 TB per second.

## The KV cache: what keeps decode fast

To write the next token, the model has to look back at everything before it. That lookup is called attention.

Take the sentence "The cat sat on the mat because it was tired." When the model reaches "it", it needs to work out what "it" refers to. Every earlier word offers two things: a key, which says what kind of thing it is, and a value, which is the information it carries. The word "it" asks a question, the model scores that question against every key, and "it" takes in the values in proportion to the scores. If "cat" scores 80% and "mat" scores 15%, then "it" ends up carrying mostly cat.

The keys and values of earlier words never change, so the engine saves them instead of working them out again for every new token. That saved pile is the KV cache, for key and value. Without it, writing token 500 would redo the work for tokens 1 to 499.

The cache is what makes decode fast, and it is also what fills the GPU's memory.

## GPU memory is a token budget

The first server I started refused to run.

The weights took 51 GiB of an 80 GiB card. vLLM then tried to make room for 1,024 requests at once, its default, and stopped with this error:

```
ValueError: max_num_seqs (1024) exceeds available Mamba cache blocks (459).
```

To read that error you need one fact about this model: it is a hybrid. Its model card says 48 of its 64 layers use a cheaper kind of attention, one that keeps a fixed-size block of state for each running request. vLLM calls that a Mamba cache block. Only the other 16 layers keep a KV cache that grows with every token.

So this model spends memory in two ways: a fixed block for each running request, and a little more for each token. The memory left after the weights had room for 459 blocks, and the server would not promise 1,024 requests. I lowered the limit to 64 and it started.

Once it was up, the server reported the token side of the budget. It had 26.1 GiB available for the cache, enough for 308,955 tokens. That is 9 requests if each one uses the full 32,768 tokens. The 459 from the error counts requests of any size.

I had expected to run out of speed first but memory was the first limit I hit, before the server had answered a request.

## Continuous batching: one GPU, many requests

The weights are frozen. A request cannot change them, so every request shares the same copy, and only the cache is private to each one.

A decode pass reads all the weights whether it is writing a token for one person or for fifty. So the engine stacks the requests together and runs them through in one pass.

vLLM rebuilds that stack at every token step, so a finished request leaves at once and a waiting one takes its place. This is called continuous batching, and it keeps the GPU full.

I ran the same load test with 1 request at a time, then with 16:

| Requests at once | Output tokens per second | Wait for the first token | Gap between tokens |
| --- | --- | --- | --- |
| 1 | 48 | 94 ms | 20.2 ms |
| 16 | 499 | 952 ms | 24.8 ms |

Sixteen people got ten times the total output, and each one's tokens came only 23% slower.

The wait for the first token grew tenfold, and much of that is my load test. All 16 requests were the same length, so they finished together and the next 16 arrived in the same instant. In a later test on real conversations, with mixed lengths and shorter prompts, the wait at 16 at once was 110 ms.

There is still a trade between total work done and how fast each person's answer arrives. A chat app wants the fast answer. An overnight batch job wants the total.

## Quantization: FP8 and NVFP4

Each weight normally takes 16 bits. Quantization stores most of them in fewer. This model is published in two smaller versions: FP8, which uses 8 bits, and NVFP4, a 4-bit format from NVIDIA.

Here are all three, each on one GPU:

| Measure | 16-bit | FP8 | NVFP4 |
| --- | --- | --- | --- |
| Weights in memory | 51.0 GiB | 28.4 GiB | 19.8 GiB |
| Tokens the cache holds | 308,955 | 603,198 | 714,877 |
| Output tokens per second, 1 request | 48 | 78 | 99 |
| Output tokens per second, 16 at once | 499 | 751 | 752 |
| Wait for the first token, 4,096-token prompt | 343 ms | 230 ms | 324 ms |

A smaller model helped in two ways. It left more memory for the cache, so more requests fit, and each decode pass had less memory to read, so tokens came out faster.

FP8 was the better all-round choice on this card, and the only one that also made reading the prompt much faster. NVFP4 won on memory and on single-request speed, but it read prompts no faster than the 16-bit version. It is built for a newer generation of cards than the one I rented. I suspect this card stores the weights in 4 bits and still does the arithmetic at higher precision, though the log does not say.

I did not measure answer quality. Faster and smaller says nothing about whether the answers are as good, and that is the part of this trade I understand least.

Every single-GPU test after this one uses the FP8 version.

## Prefix caching: reusing a shared opening

Many requests share an opening. A long system prompt is the usual example. If the server has already read that opening once, it can reuse the saved keys and values.

I sent 20 requests, one at a time, that all began with the same 30,000 tokens. Here is the wait for the first token on each one, in milliseconds, with the server reusing its cache:

```
1968, 172, 180, 165, 156, 169, 164, 183, 171, 168, 168, 169, 172, 149, 163, 165, 168, 169, 168, 166
```

And the same 20 requests with that reuse turned off:

```
1931, 1911, 1905, 1909, 1909, 1923, 1909, 1924, 1922, 1919, 1911, 1913, 1921, 1909, 1916, 1913, 1910, 1919, 1905, 1917
```

With reuse on, only the first request paid the two seconds. The rest started eleven times sooner, and the whole job took 16 seconds where it had taken 48. This is the best case: one shared opening, one request at a time, and nothing else competing for the cache.

## Speculative decoding: guessing ahead

Speculative decoding guesses several tokens ahead cheaply, then has the full model check all the guesses in a single pass. Every correct guess is a token the model did not have to write the slow way.

This model ships with a small built-in guesser, so it needed no second model. vLLM calls the method MTP, for multi-token prediction. I set it to guess three tokens ahead and ran it on real conversations, because how often a guess is right depends on what the model is writing. I left the model's default sampling settings in place (temperature 1.0, top-k 20, top-p 0.95).

Output in tokens per second, on real conversations with prompts of about 230 tokens:

| Requests at once | Without guessing | Guessing 3 ahead |
| --- | --- | --- |
| 1 | 80 | 144 |
| 16 | 944 | 1,517 |

That is 80% more for one request and 61% more under load. A guess only counts if every guess before it was right, so each further guess pays off less often. The tuning loop in the next section found where that stops being worth it.

## Tuning with an LLM in the loop

Before handing the settings to a loop, I changed two by hand.

Storing the cache in 8 bits instead of 16 let the same memory hold 1.7 times the tokens. It bought nothing at my load, where the cache was nowhere near full, and speed fell by about 2%.

Capping the server at 8 running requests while 16 arrived cut output from 751 to 478 tokens per second. The wait for the first token rose from 639 ms to 2,423 ms. The eight that were running got a steadier stream in return: their 99th-percentile gap between tokens fell from 31.7 ms to 14.9 ms.

The other approach is to stop turning knobs by hand. Give an LLM a goal, let it change one setting at a time, rerun the test, and keep what works.

The goal I set was the most output with 32 requests at once on real conversations, with no failed requests and a first token within two seconds. The loop varied two settings. One is how many tokens to guess ahead. The other is the per-step token budget, the most tokens the server processes in one step, which is 8,192 by default. The loop ran nine rounds in half an hour:

| Change from the baseline | Output tokens per second |
| --- | --- |
| None | 1,463 |
| Guess 1 token ahead | 1,986 |
| Guess 2 ahead | 2,184 |
| Guess 3 ahead | 2,256 |
| Guess 4 ahead | 2,083 |
| Guess 5 ahead | 2,008 |
| Per-step token budget 16,384 | 1,550 |
| Guess 3 ahead, per-step token budget 16,384 | 2,259 |
| Guess 3 ahead, per-step token budget 32,768 | 2,279 |

Guessing three tokens ahead gave 54% more output. Raising the per-step token budget added 6% alone. On top of the guessing it added 1% or less, which is inside the run-to-run noise I saw.

The guessing rows rise and then fall, and the acceptance rates explain it. In the round that guessed five ahead, the guesses were right 70%, 47%, 32%, 22%, and 16% of the time. Every guess costs work whether it is right or not, so past three the server was paying more to check guesses than the guesses saved. Guessing costs memory as well. With three guesses the cache held 453,667 tokens, down from 603,198.

The first round also ruled things out before any time went into them. It showed all 32 requests running and the cache 14% full, so the loop skipped the cache settings.

## vLLM against SGLang

I ran the same FP8 model and the same load through SGLang, the other engine people kept naming. SGLang ran on its defaults, and vLLM had its request limit lowered to 64. On speed they tied: 78 and 80 tokens per second for one request, and 751 and 749 for 16 at once.

They differed in two other ways. SGLang's first start took 266 seconds against vLLM's 80, and its log says most of that was a one-time compile that can be done ahead. And where vLLM had refused to start over the per-request memory limit, SGLang lowered its own limit to 20 running requests and told me how to raise it.

## Stability: an hour of mixed load

It might seem reasonable to call a setup stable when it runs for an hour or two under a mix of short and long prompts and nothing breaks.

I ran the FP8 server with no guessing, 8 requests at a time, with prompts from about 130 tokens to about 9,000. The run lasted 61 minutes, 51 of them under load. The server answered 4,800 requests and failed none. For each prompt size, speed at the end was within 4% of speed at the start, and the GPU peaked at 60 degrees. The setting the tuning loop picked got a shorter check: 16 minutes, 1,600 requests, none failed.

That is the bottom of that range, on one GPU, at a light load, with prompts well under the model's limit.

## Tensor parallelism against two replicas

The model fit on a single card, so I had a choice about my two GPUs. I could split one copy of the model across both, or run two separate copies, one per card. Separate copies are called replicas. These tests use the 16-bit version again.

Splitting is called tensor parallelism. Every layer is cut in half, and the two GPUs trade results inside every layer, so they talk constantly. The cards count the data that crosses NVLink. With the model split, over a terabyte crossed it during a four-minute run. With two replicas, that count did not move.

I had read that replicas win on total throughput when the model fits on one card, so I expected the split to lose. Both setups in this table use both GPUs and carry 32 requests in total:

| Setup | Output tokens per second | Wait for the first token |
| --- | --- | --- |
| Two replicas, 16 requests each | 998 | 952 ms |
| One copy split across both GPUs | 1,490 | 506 ms |

The split won by 49%, and it started answering in about half the time. A single request ran 1.8 times faster on the split copy than on one GPU, where 2 times would be perfect.

Most of that comes from how decode works. Decode is limited by how fast a GPU reads its memory, and with the model split each GPU reads half the weights for every token. NVLink kept the cost of the two GPUs talking near 10%.

The light load matters too. At 16 requests per GPU, neither setup was close to full. The split copy's output still grew 1.7 times when I doubled its load from 16 requests to 32. So this test shows the split's faster tokens. The rule I had read is about throughput at the ceiling, and I never reached either setup's ceiling.

The cache surprised me too. I expected it to double with two cards, and it grew four times, to 1,257,889 tokens. Each GPU held half the weights, which left it twice the free memory, and it stored only half of each token's cache.

I could not test a slow link on this machine. Replicas also keep serving if one GPU dies, which is a reason to run them that has nothing to do with speed.

## Kubernetes: one pod per GPU

Last, I ran the same servers on Kubernetes. A pod is one running copy of the server in a container. I asked for two pods with one GPU each, and put a Service, which is a single address, in front of both. I used k3s, a small Kubernetes that runs on one machine, and the 16-bit model.

Kubernetes does not know what a GPU is until three layers are in place. The driver lets the machine use the GPU. NVIDIA's container runtime lets a container use it. A small plugin from NVIDIA tells Kubernetes how many GPUs the machine has, so it can hand them out. The first two were already on the machine I rented. My part was three steps: install Kubernetes, tell it NVIDIA's runtime exists, and install the plugin. After that, each pod asked for one GPU and got a different one. Inside its container, it could see only that one.

The pods did not start the first time. I had named the Service `vllm`. Kubernetes gives every pod a set of variables named after each Service, and one of them came out as `VLLM_PORT`, which is also the name of one of vLLM's own settings. vLLM found a network address where it expected a port number and stopped. Renaming the Service fixed it.

With the pods up, I ran the same load test through the one address. A single request ran about 1% slower than on the same server started by hand. With 32 at once I got 922 tokens per second, 8% under the 998 from the two replicas I had started by hand.

The 8% came from how the requests were spread. By hand, I had sent 16 to each replica. Kubernetes put 24 on one pod and 8 on the other, and left them there for the whole test. The default Service proxy picks a pod at random for each new connection and does not look at how busy the pod is. My load test kept its connections open, so the first draw stuck. Another draw would give another number. For requests that run for many seconds, a random pick per connection is a poor fit.

Then I deleted a pod while 8 requests at a time were flowing. Kubernetes noticed and created a replacement in under a second. The replacement waited 31 seconds for the old pod to shut down and give up its GPU, then took 88 seconds to start and load the model. Kubernetes sent it no traffic until it reported ready, so the surviving pod carried everything for those two minutes. Three of the 700 requests failed, the ones the deleted pod was in the middle of answering.

## Problems I ran into

Four things failed to start that evening:

| What failed | Why |
| --- | --- |
| The first server | Its default of 1,024 requests at once was more than the memory could hold |
| The FP8 model | It needs a GPU program compiled on the machine, and the compiler was not on the search path |
| The FP8 model again | The compiler I pointed it at was a different release from its own header files |
| Both Kubernetes pods | The Service's name collided with one of vLLM's settings |

All four were configuration, and I found each one by reading the log.

## What I got wrong

I expected two replicas to beat one split copy. At the load I tested, the split won by 49%, and I never filled either one.

I expected the cache to double when I split the model. It grew four times.

I expected NVFP4 to be slow on a card that was not built for it. For a single request it wrote tokens twice as fast as the 16-bit version.

I assumed guessing ahead would show nothing on random prompts, so I tested it only on real conversations. The mixed-load check uses random prompts, and there the first guess was right 60% of the time. The likely reason is that the model answers random prompts with repetitive text.

My first fix for the FP8 failure was a guess that I did not check, and it failed. The second one I checked against vLLM's code first, and it worked.

## What I did not measure, and what comes next

I did not measure answer quality at any precision, a load heavy enough to fill a GPU, or a slow link between the GPUs. Everything ran on one virtual machine, so none of it speaks for a cluster or for bare metal. Most of the load tests used random tokens as prompts, all the same length, so their first-token waits are worse than mixed traffic would see. The tuning result belongs to one model, one GPU, and one kind of traffic.

Next I would fill the GPUs and find where replicas catch the split copy. I would try a model too big for one card, where splitting is the only option, and measure answer quality at each precision. I would also put a router in front of the pods that sends each request to the least busy one.
