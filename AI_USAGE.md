# AI usage

This project was designed, built and operated with an AI coding agent (Muse, by Meta) working under the direction of the project owner, Ariq Bagus. The owner set the goal, the limits and the acceptance criteria; the agent wrote and ran the code, executed the on-chain transactions from keys held outside this repository, and assembled the evidence in EVIDENCE.md.

At runtime, agent.mjs is a deterministic Node.js program. It reads bills.json, links the agent key under the owner's on-chain rules through the QoreChain SDK, submits each payment, and records the chain's verdicts. It makes no LLM calls and contains no limit logic of its own: every spending limit is enforced by the chain, which is the point of the project.
