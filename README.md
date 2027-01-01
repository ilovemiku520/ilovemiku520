# ilovemiku520

I work on **LLM inference and agent evaluation**. I like questions I can answer with a benchmark or a failing test.

### When can a CPU skip work during prefill?

In [vLLM PR #78124](https://github.com/vllm-project/vllm/pull/78124), I proposed skipping vocabulary scoring for prompt chunks that need no scores. On an Arm CPU, median latency fell **14.3% and 15.6%** in two suffix-scoring workloads with SmolLM2-135M. The benchmark includes dense scoring and generation controls.

[Inspect the patch](https://github.com/ilovemiku520/vllm-cpu-bench/blob/main/candidate.patch) · [Verify the timing table](https://github.com/ilovemiku520/vllm-cpu-bench#check-the-evidence)

### Can an agent get full reward after skipping an identity check?

[Retail Trace Evaluator](https://github.com/ilovemiku520/retail-trace-eval) checks the order of tool calls. In two rewarded τ-bench episodes, the simulator accepted three writes without a successful identity lookup. The audit separates rejected attempts from writes that took effect.

[Inspect the calls](https://github.com/ilovemiku520/retail-trace-eval/blob/main/sample/tau.md) · [Replay the public traces](https://github.com/ilovemiku520/retail-trace-eval#replay-recorded-model-runs)

### More work

- [Locale Scope Bench](https://github.com/ilovemiku520/locale-scope-bench) — How much does a language preference added by a test writer change the recommendations? [Replay the comparisons](https://github.com/ilovemiku520/locale-scope-bench/blob/main/replay/README.md).
- [Egocentric motion reconstruction](https://github.com/ilovemiku520/egocentric-motion-reconstruction/blob/main/README.en.md) — Reconstructing body and hand motion from head-mounted stereo cameras and an IMU. [Watch the demo](https://github.com/ilovemiku520/egocentric-motion-reconstruction/blob/main/demo.mp4).
- [A sign error in multilingual grading](https://github.com/openai/simple-evals/pull/145#issuecomment-7951689372) — A contributor tested my Unicode digit patch and found a false positive. [I added a regression test](https://github.com/openai/simple-evals/pull/145#issuecomment-7986364604) and kept the PR in draft pending a parser fix.

<p align="center">
  <a href="https://x.com/Sanye_mitsuyo/status/2094375527863963797">
    <img src="https://cdn.jsdelivr.net/gh/ilovemiku520/ilovemiku520@main/assets/miku.webp" alt="Hatsune Miku offering a graphics card — animation by 三夜 (@Sanye_mitsuyo)" width="600" height="418">
  </a>
</p>


## Contact
- Google Email: [hatsunemikuismymaster@gmail.com](mailto:hatsunemikuismymaster@gmail.com)

[MITNC-1.0](LICENSE) covers my original contributions only.
