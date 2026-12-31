# Abdul M.

AI engineer and researcher, working across the stack from neural network internals to LLM systems in production: deep learning, transformers, agents, retrieval, voice, and the evals and inference engineering that make them reliable and cheap to run.

Founder of [Agentimus](https://www.agentimus.io).

## Projects

- **[agent-harness](https://github.com/abdulm-ai/agent-harness):** a small, readable agent loop in TypeScript with the production parts: typed tools with model-actionable errors, idempotent side effects, approval gates, step/token/time budgets with a handoff, schema and domain checks on the output, confidence routing from real signals, and replayable traces. Runs on OpenAI or Anthropic, with a 12-case eval scored per field.
- **[context-graph](https://github.com/abdulm-ai/context-graph):** a Claude Code plugin that records a session as a graph and, after `/compact` or `/clear`, rebuilds the context by calculation instead of a model-written summary: Dijkstra on `-log p` edge weights for relevance (with heat diffusion as the alternative), exponential decay with rehearsal, an exact knapsack under a token budget, and constraints pinned word for word. Benchmarked against `/compact` on planted facts, token cost and the next task.
- **[endless-learner](https://github.com/abdulm-ai/endless-learner):** a game agent that learns from its own failures and trains for days on a laptop CPU, with the network, backprop, Adam and Double DQN written from scratch on NumPy. It has a solvable-level generator with no top tier, a death bank, prioritised replay, an endless curriculum, and continual backprop against plasticity loss. 226M steps and 15 ablation runs measured which of those helped: replaying old tiers mattered most, and two of the failure tricks made it worse.
- **[extraction-evals](https://github.com/abdulm-ai/extraction-evals):** schema-constrained extraction from receipts and invoices, with an eval harness that scores every field separately: bootstrap intervals by document, Hungarian line-item matching, McNemar per field with Holm correction, and a diff that exits 1 on a regression. It caught a prompt change that dropped vendor-name accuracy from 99% to 73% while the mean moved 1.6 points, compares five confidence signals on risk-coverage, and audits the gold (10 of 100 CORD test receipts had a label error).
- **[grokking-circuits](https://github.com/abdulm-ai/grokking-circuits):** a one-layer transformer that groks `(a + b) mod 113` on a laptop CPU, then reverse-engineered from its weights with no interpretability library. Neuron clustering in the 2D Fourier basis finds the three frequencies it uses, a three-cosine fit explains 98.8% of logit variance, and Nanda et al.'s excluded and restricted losses over 49 checkpoints show the circuit forming thousands of steps before test accuracy moves.
- **[memorization-audit](https://github.com/abdulm-ai/memorization-audit):** how much small fine-tuned language models memorise about people, and whether deduplication, scrubbing, LoRA, DP-SGD and machine unlearning remove it. Synthetic records with planted secrets, attacked with canary exposure, extraction and membership inference, on 3 seeds. An ordinary fine-tune of Pythia-410M gave up the exact emails of over 4,600 of about 6,450 people; DP at epsilon 8 cut that to 9 to 13. All four unlearning methods stop when a loss attack can't find the forgotten people, and in the worst run 175 of 350 still had an identifier that came out word for word.
- **[unsure-or-open](https://github.com/abdulm-ai/unsure-or-open):** telling "the model doesn't know" from "the question has more than one good answer" with only the model's own samples, on a laptop CPU with no paid API. Semantic entropy flags 91% of list-shaped open questions as uncertain; contradiction between samples, scored by a DeBERTa-v3 NLI model, separates them from wrong answers at AUROC 0.95 against 0.86 for U_EigV, on Qwen 2.5 1.5B with a second family as a check. It fails on single-claim and ambiguous questions, and the README says where and why. Ships as `unsure "question"`.
- **[vibe-armor](https://github.com/abdulm-ai/vibe-armor):** security rules an AI coding agent follows while it builds, at three levels roughly matching OWASP ASVS 1 to 3, installed for Claude Code, Cursor, Copilot, Codex, Windsurf, Gemini CLI and Cline. The audit pairs a zero-dependency scanner (58 line rules, 17 project checks, git history, npm audit) with an agent review of what patterns can't see, then scores the findings in code, not by the model, so the number is the same every run. On a planted Next.js and Supabase app the scanner caught 13 of 16 mistakes and the review the other 3.

## Areas

- **Deep learning:** neural network architectures, transformers and attention, embeddings and representation learning, optimisation and training dynamics
- **LLMs:** pre-training and fine-tuning (LoRA, QLoRA), instruction tuning, RLHF and DPO, tokenisation, context length, structured and constrained decoding
- **Inference efficiency:** quantisation, distillation, speculative decoding, KV-cache reuse, batching, prompt caching, routing between small and large models
- **Agents:** tool design, planning loops, state and retries, idempotent side effects, human approval on risky actions
- **Retrieval:** chunking, hybrid search, reranking, answers grounded in cited sources
- **Voice:** realtime speech pipelines, turn-taking, latency budgets, telephony
- **Reliability:** eval sets, regression tests for prompt and model changes, tracing, cost and latency tracking

## Research interests

- **Machine consciousness:** what current theories (global workspace, integrated information, higher-order theories) would predict for artificial systems, and what, if anything, could count as evidence
- **Cheaper inference:** getting the same quality for a fraction of the compute

## Elsewhere

[Medium](https://medium.com/@abdul-m) · [Substack](https://substack.com/@abdu1m) · [LinkedIn](https://www.linkedin.com/in/abdulm-ai)
