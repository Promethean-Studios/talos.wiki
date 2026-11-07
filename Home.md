# Talos: Complete Project, Training, and Usage Guide

**Project:** Promethean Studios\
**Repository:** `Promethean-Studios/talos`\
**Document status:** Working technical guide\
**Last updated:** 2026-11-07

> **Important accuracy note**
>
> This guide separates confirmed historical project facts from current
> design targets and items that must be checked against the live
> repository. Talos has changed direction during development. Do not
> treat an old checkpoint, training run, hyperparameter, or proposed
> architecture as the current production configuration. The repository's
> code, config files, tokenizer artifacts, dataset manifests, and
> checkpoint metadata are the final authority.

------------------------------------------------------------------------

## 1. What Talos is

Talos is Promethean Studios' in-house language-model project. Its
current product direction is a **small, efficient conversational model**
intended to provide useful chatbot behavior without requiring the
infrastructure or operating cost of a frontier-scale general assistant.

The project prioritizes:

-   Useful capability per parameter and per training token.
-   Efficient training and inference on constrained hardware.
-   Control over model architecture, tokenizer, data, evaluation, and
    deployment.
-   Reproducible training runs and verifiable checkpoints.
-   A model that can be deployed economically rather than depending on
    enormous data-center capacity.

Talos is not currently being designed as a specialized deep-code agent.
In particular, a small context window is a real limitation for long
coding sessions, large repository analysis, and tasks that require
retaining extensive code or tool history. Do not market those
capabilities unless they are implemented and demonstrated.

### Product scope

**Primary role:** lightweight conversational chatbot.

**Not guaranteed by the current scope:**

-   Frontier-level general reasoning.
-   Reliable autonomous tool use.
-   Deep multi-file coding sessions.
-   Long-context document analysis.
-   Production-grade factual accuracy without retrieval or verification.
-   Strong performance simply because the parameter count is large.

A model's size is not a capability guarantee. Data quality,
tokenization, training stability, objective, architecture, inference
settings, and evaluation all matter.

------------------------------------------------------------------------

## 2. Model family and naming

The project has explored several model sizes and names. The following is
the historical/current planning map, not a claim that every model is
released or production-ready.

  -----------------------------------------------------------------------
  Name                    Intended scale / role   Status
  ----------------------- ----------------------- -----------------------
  Talos Mini              Very small experiments, Experimental history
                          including approximately 
                          254K and 1M parameter   
                          variants                

  Talos 10M               Small language-model    Trained; historical
                          experiment              checkpoint

  Styx                    Approximately           Historical experiment;
                          100M-parameter          do not assume it is the
                          experiment              active foundation

  Argo                    Approximately           Current larger-model
                          1B-parameter target     direction / target

  Pega, Dios, Nyx         Names discussed for     Naming concepts, not
                          future family variants  confirmed releases
  -----------------------------------------------------------------------

The project's naming analogy has been discussed as a family structure,
but names do not imply equivalent capability to any external vendor's
models.

### Important lineage decision

The 100M Styx run should be treated as an experiment with lessons, not
automatically as the base for Argo. The project has considered starting
a clean 1B training path to avoid carrying forward incompatible
tokenizer, data, or checkpoint assumptions.

Before resuming any checkpoint, verify:

1.  Exact model architecture and parameter count.
2.  Tokenizer file and tokenizer hash.
3.  Vocabulary size and special-token IDs.
4.  Dataset identity, version, and preprocessing.
5.  Sequence length and packing behavior.
6.  Optimizer and scheduler state.
7.  Checkpoint format and model-code compatibility.

A checkpoint that loads is not necessarily a checkpoint that should be
continued.

------------------------------------------------------------------------

## 3. Architecture

### 3.1 What the architecture defines

A decoder-only autoregressive Transformer predicts the next token from
the preceding context. The core configuration normally includes:

-   Vocabulary size.
-   Hidden dimension.
-   Number of Transformer layers.
-   Number of attention heads.
-   Number of key/value heads when grouped-query attention is used.
-   Feed-forward network dimension.
-   Maximum sequence length.
-   Normalization and activation choices.
-   Positional encoding.
-   Bias and embedding/output-weight tying choices.
-   Attention implementation and numerical precision.

These values must come from the active model configuration. Do not copy
values from an older experiment into a new run without checking
compatibility.

### 3.2 Historical configurations

The project has recorded the following historical configurations:

  -----------------------------------------------------------------------
  Experiment                          Parameters / dimensions previously
                                      recorded
  ----------------------------------- -----------------------------------
  Mini 254K                           254,272 parameters; vocabulary
                                      1,024; hidden size 64; 2 layers; 4
                                      attention heads; 2 KV heads;
                                      sequence length 512

  Mini 1M                             1,000,320 parameters; hidden size
                                      128; 3 layers; 8 attention heads; 4
                                      KV heads

  Styx 100M                           96,482,304 parameters; vocabulary
                                      1,024; hidden size 1,024; 6 layers;
                                      64 attention heads; 32 KV heads;
                                      sequence length 512

  Talos 10M                           A historical run used a tokenizer
                                      with vocabulary size 396
  -----------------------------------------------------------------------

These are historical records. They are not a substitute for reading the
current config files.

### 3.3 Argo / 1B direction

Argo is the approximately 1B-parameter target. A 21-layer primary preset
has been discussed, alongside alternative 16-layer and
feed-forward-adjusted variants. The exact final architecture must be
calculated and verified from the actual configuration before training.

Do not label a preset "1B" based only on its name. Count parameters from
the instantiated model and record the exact count in the run manifest.

A proper architecture review should check:

-   Actual parameter count, including embeddings and output head.
-   Attention head dimensions and divisibility.
-   KV-head grouping.
-   Feed-forward dimension and activation.
-   Memory required for weights, gradients, optimizer states, and
    activations.
-   Sequence-length implications for attention memory and compute.
-   Compatibility with the intended attention kernel.
-   Whether the selected precision is supported by the hardware.

### 3.4 Context length

Context length is the maximum number of tokens the model can process in
one sequence, subject to the implementation and memory budget.

A 512-token context is short for modern assistant workloads. It may be
adequate for short conversational turns, but it is not adequate for deep
coding sessions or large-document work. Increasing context length
increases memory and compute costs, especially during training and
prefill.

Do not advertise long-context capability unless the model was trained
and evaluated at the advertised length.

------------------------------------------------------------------------

## 4. Tokenizer

The tokenizer converts text into token IDs. The model learns over those
IDs, not directly over characters or words.

### 4.1 Tokenizer rules

-   The tokenizer used for training must be the same tokenizer used for
    inference.
-   Preserve the tokenizer file with every training run.
-   Record its SHA-256 hash.
-   Record vocabulary size and special-token IDs.
-   Do not silently substitute a tokenizer when loading a checkpoint.
-   Do not assume a requested vocabulary size was achieved; inspect the
    saved tokenizer.

### 4.2 Historical tokenizer facts

-   One Talos 10M tokenizer artifact was recorded with vocabulary size
    **396**, not the expected 1,024.
-   A separate Styx-era configuration used vocabulary size **1,024**.
-   Historical datasets used different EOS and padding token IDs. One
    recorded dataset used EOS 1021 and PAD 1022; another used EOS 0 and
    PAD 0.

These differences matter. A tokenizer or special-token mismatch can make
training appear to run while producing invalid or degraded behavior.

### 4.3 Validation checklist

Before training:

1.  Load the tokenizer from the exact run directory.
2.  Print vocabulary size.
3.  Print BOS, EOS, PAD, and any other special-token IDs.
4.  Encode and decode representative samples.
5.  Verify that the model embedding table has the same vocabulary size.
6.  Verify that data preprocessing writes IDs from this tokenizer.
7.  Save the tokenizer hash in the run manifest.

Example inspection snippet (adjust the path and tokenizer library to
match the repository):

``` python
from pathlib import Path
import hashlib

tokenizer_path = Path("data/tokenizer.json")
raw = tokenizer_path.read_bytes()
print("SHA256:", hashlib.sha256(raw).hexdigest())
print("Bytes:", len(raw))
```

This snippet hashes the artifact; it does not validate tokenizer
semantics by itself.

------------------------------------------------------------------------

## 5. Training data

Training data is one of the largest determinants of model quality. More
tokens are not automatically better. Duplicates, low-quality text,
inconsistent formatting, leakage, and incorrect labels can waste compute
or damage behavior.

### 5.1 Current data direction

The project has discussed a larger training corpus in the approximate
range of **2--4 billion tokens** for the 1B direction, with a mix of
factual/educational material and grammar/language-focused material.

This is a planning target, not a verified final dataset manifest. The
final mixture, token count, licensing, quality filters, and
train/validation split must be documented before a production run.

The goal is a balanced, coherent corpus, not a token-count milestone for
its own sake.

### 5.2 Historical datasets and runs

Previously recorded data includes:

-   `fw-edu-250m`: approximately 205.0M training tokens and 15.0M
    validation tokens in one recorded preparation.
-   `fw-edu-2b`: one recorded preparation contained approximately 253.3M
    training tokens and 13.5M validation tokens in the inspected split.
-   A prior Styx training budget was recorded at approximately 204.4M
    tokens.
-   A later Styx run was described as using approximately 600M tokens
    over multiple epochs.

The dataset label is not a reliable token-count guarantee. A dataset
named `2b` may contain fewer tokens in a particular prepared split or
revision. Always read the manifest and count the actual token IDs
consumed.

### 5.3 Data preparation requirements

A robust data pipeline should:

1.  Collect permitted source data.
2.  Track source, license, and provenance.
3.  Normalize text consistently.
4.  Remove corrupt and empty samples.
5.  Deduplicate exact and near-duplicate content where practical.
6.  Filter boilerplate, navigation text, spam, and low-value material.
7.  Split train and validation data without leakage.
8.  Tokenize with the exact training tokenizer.
9.  Pack sequences consistently.
10. Preserve EOS boundaries correctly.
11. Write shard metadata and checksums.
12. Record token counts from the final serialized dataset.

### 5.4 Validation split

The validation set must be held out from gradient updates. It should
represent the intended data distribution and be stable enough to compare
runs.

Do not tune repeatedly against a tiny or contaminated validation set and
then treat the result as an unbiased measure of generalization.

### 5.5 Data licensing and privacy

Maintain a record of dataset source and license. Do not assume public
availability means unrestricted training rights. Exclude private user
data, secrets, credentials, and material without a defensible right to
use it.

------------------------------------------------------------------------

## 6. Training strategy

### 6.1 Pretraining

Pretraining teaches the model general next-token prediction behavior
over the selected corpus.

A typical causal-language-model objective is:

\[ `\mathcal{L}`{=tex} =
-`\frac{1}{N}`{=tex}`\sum`{=tex}*{t=1}\^{N}`\log `{=tex}P(x_t
`\mid `{=tex}x*{\<t}) \]

The model predicts each token using only preceding tokens. Padding
positions must be masked from the loss.

### 6.2 Training phases

A sensible run structure is:

1.  **Smoke test:** a very small run to validate imports, data loading,
    forward/backward passes, optimizer, checkpoint save, and resume.
2.  **Stability run:** enough steps to detect numerical instability and
    throughput problems.
3.  **Main training:** the approved dataset mixture and schedule.
4.  **Validation:** periodic evaluation on the held-out split.
5.  **Checkpoint selection:** choose based on validation and behavioral
    evaluation, not training loss alone.
6.  **Inference evaluation:** test actual generated responses under
    fixed settings.
7.  **Release packaging:** publish model, tokenizer, config, metadata,
    and limitations together.

### 6.3 Learning rate

There is no universally correct learning rate. It depends on model size,
optimizer, batch size, data, warmup, schedule, and numerical precision.

A historical Styx run used a learning rate of 0.003 with a cosine
schedule and a warmup budget recorded at 10M tokens. That value is
**not** a recommendation for Argo. Copying it into a 1B run without a
controlled sweep would be poor experimental practice.

For each run, record:

-   Peak learning rate.
-   Warmup steps or warmup tokens.
-   Scheduler and decay settings.
-   Minimum learning rate.
-   Weight decay.
-   Gradient clipping threshold.
-   Optimizer and beta/epsilon values.
-   Effective batch size in tokens.

### 6.4 Batch size

Distinguish per-device micro-batch size from effective global batch
size.

\[ B\_{`\text{effective}`{=tex}} = B\_{`\text{micro}`{=tex}}
`\times`{=tex} N\_{`\text{devices}`{=tex}} `\times`{=tex}
N\_{`\text{accumulation}`{=tex}} \]

For fixed sequence length:

\[ `\text{tokens per optimizer update}`{=tex} =
B\_{`\text{effective}`{=tex}}
`\times `{=tex}`\text{sequence length}`{=tex} \]

Use gradient accumulation when the desired effective batch does not fit
in device memory. Do not increase the micro-batch until it causes
out-of-memory errors.

### 6.5 Precision and quantization

These are different concepts:

-   **Training precision** controls the numerical format used during
    training, such as FP32, BF16, or FP16.
-   **Quantization** reduces the precision used to store or run model
    weights, commonly after training.

BF16 is often attractive on supported hardware because of its wider
exponent range than FP16. Hardware support must be checked. FP16 may
require loss scaling. FP32 is more memory-intensive.

Do not confuse BF16 training with an INT8 or 4-bit quantized release.
Train and validate the base model first, then evaluate quantized
variants against the same test suite.

### 6.6 Attention optimization

FlashAttention or another memory-efficient attention implementation can
reduce memory use and improve speed when supported by the hardware and
code.

It does not eliminate the fundamental cost of longer contexts. Verify
that the implementation is actually active; an installed package does
not prove the training run is using it.

### 6.7 Epochs and token budget

An epoch is one pass over the training dataset. Multiple epochs can
improve learning, but they can also increase memorization and
overfitting.

Track tokens consumed, not just epochs. For large corpora, token budget
is a more useful cross-run comparison.

Use validation loss, held-out perplexity, duplicate/leakage checks, and
behavioral evaluations to decide whether additional training helps.

------------------------------------------------------------------------

## 7. Running training

### 7.1 Environment

The project has used Google Colab for training experiments. Hardware
availability varies by session. Do not assume a specific GPU will be
assigned.

Before a run, record:

-   GPU model and available VRAM.
-   CPU and system RAM.
-   CUDA and driver versions.
-   PyTorch version.
-   Python version.
-   Repository commit.
-   Dataset version and hashes.
-   Tokenizer hash.
-   Training config.
-   Output/checkpoint directory.

### 7.2 Clone and install

A typical notebook setup begins by cloning the repository and installing
its declared dependencies. The exact dependency command should follow
the current repository README and requirements files.

``` bash
git clone https://github.com/Promethean-Studios/talos.git
cd talos
```

Do not invent a `pip install talos` package workflow. A repository
checkout is not proof that a published PyPI package exists.

### 7.3 Training entry point

A previously used training entry point was:

``` bash
python scripts/train_oasst1.py
```

The module form was also identified as valid:

``` bash
python -m scripts.train_oasst1
```

These are historical entry-point references. Confirm that the script
still exists and inspect its current arguments before launching. Do not
assume the OASST1 script is the correct entry point for a new Argo
pretraining run.

Inspect available arguments with the script's supported help option, for
example:

``` bash
python scripts/train_oasst1.py --help
```

If no help option exists, inspect the script and its config-loading
code.

### 7.4 Smoke test before spending compute

Run a short test that verifies:

-   Dataset files are found.
-   Token IDs are within vocabulary range.
-   Model output shape is correct.
-   Loss is finite.
-   Gradients are finite.
-   Optimizer updates parameters.
-   Checkpoint saves.
-   Checkpoint reloads.
-   Training resumes at the expected step.
-   Validation runs without modifying weights.

A run that cannot pass this test should not be given a long GPU
allocation.

### 7.5 Colab persistence

Colab runtimes can disconnect or be reclaimed. Store checkpoints and
important artifacts on persistent storage, not only in the ephemeral
runtime.

Recommended directory layout:

``` text
Talos/
  runs/
    <run_id>/
      config.json
      manifest.json
      logs/
      checkpoints/
      tokenizer/
      eval/
  datasets/
    <dataset_id>/
      manifest.json
      shards/
```

Avoid overwriting the only known-good checkpoint. Keep at least one
verified recovery checkpoint separate from the active output.

------------------------------------------------------------------------

## 8. Checkpoints and resuming

A complete resumable training checkpoint should ideally include:

-   Model weights.
-   Optimizer state.
-   Scheduler state.
-   Gradient scaler state, if used.
-   Global step and tokens consumed.
-   Random-number-generator states.
-   Model configuration.
-   Tokenizer identity.
-   Dataset identity and position/sampler state.

A weights-only export is useful for inference but may not be sufficient
for exact training resumption.

### Resume compatibility checklist

Before resuming, confirm:

-   Same architecture and parameter shapes.
-   Same tokenizer and vocabulary.
-   Same special-token IDs.
-   Same dataset identity or a deliberate transition plan.
-   Compatible optimizer and scheduler state.
-   Compatible code and checkpoint format.

The project previously encountered a checkpoint rejection because the
corpus identity did not match. That protection is useful. Do not bypass
it merely to force a run to continue.

### Checkpoint naming

Use descriptive, immutable names, such as:

``` text
step-00010000.pt
step-00020000.pt
best-validation.pt
final-inference.pt
```

Include the run ID in the parent directory and record a checksum.

------------------------------------------------------------------------

## 9. Monitoring and troubleshooting

Monitor at least:

-   Training loss.
-   Validation loss.
-   Learning rate.
-   Tokens processed.
-   Steps and optimizer updates.
-   Tokens per second.
-   GPU utilization and memory.
-   Gradient norm.
-   Overflow / skipped updates.
-   Checkpoint save status.

### Loss interpretation

Training loss decreasing is expected, but it does not prove that the
model is useful.

  -----------------------------------------------------------------------
  Observation                         Possible interpretation
  ----------------------------------- -----------------------------------
  Train and validation loss both      Learning may be progressing
  decrease                            

  Train loss decreases, validation    Possible overfitting or data
  loss rises                          mismatch

  Loss becomes NaN or Inf             Numerical instability, bad data, or
                                      optimizer issue

  Loss barely changes                 Learning rate, data, architecture,
                                      or pipeline issue

  Loss looks good but generations are Tokenizer, decoding, data, or
  broken                              objective/evaluation problem
  -----------------------------------------------------------------------

### Non-finite loss or gradients

If loss or gradients become NaN/Inf:

1.  Stop or safely checkpoint the run.
2.  Identify the first failing step.
3.  Check input token IDs and labels.
4.  Check attention and padding masks.
5.  Inspect learning rate and warmup.
6.  Check precision and gradient scaling.
7.  Check gradient norm and clipping.
8.  Reproduce with a smaller batch or FP32 diagnostic run.
9.  Do not silently skip the issue and call the run healthy.

### Repetition or degenerate generation

If the model emits repeated words, spaces, fragments, or loops:

-   Verify tokenizer/model vocabulary compatibility.
-   Verify special-token IDs.
-   Check EOS handling and stopping criteria.
-   Inspect training examples and packing boundaries.
-   Verify that the model was trained with the intended causal mask.
-   Test multiple prompts and decoding settings.
-   Compare a known-good checkpoint.
-   Evaluate logits and token distributions rather than relying on one
    sample.

A lower loss does not excuse unusable generation.

------------------------------------------------------------------------

## 10. Using a trained Talos model

The precise inference command depends on the current repository
implementation and export format. Do not assume the project exposes a
stable CLI or Python package until it is documented and tested.

### Required inference artifacts

A deployable model bundle should include:

``` text
model/
  config.json
  model.safetensors   # or documented checkpoint format
  tokenizer.json
  generation_config.json
  model_card.md
  manifest.json
```

The actual filenames may differ. The manifest should identify the exact
training run and code revision.

### Basic inference flow

A standard autoregressive inference pipeline is:

1.  Load model configuration.
2.  Load weights.
3.  Load the matching tokenizer.
4.  Tokenize the user prompt.
5.  Move tensors to the selected device.
6.  Generate tokens autoregressively.
7.  Stop on EOS or the configured stopping condition.
8.  Decode generated token IDs.

The following is **illustrative pseudocode**, not a claim that these
exact APIs exist in the Talos repository:

``` python
# Illustrative only. Replace with the repository's actual inference API.
tokenizer = load_tokenizer("path/to/tokenizer")
model = load_model("path/to/model", device="cuda")

input_ids = tokenizer.encode("Hello, Talos!")
output_ids = model.generate(
    input_ids,
    max_new_tokens=128,
    temperature=0.7,
    top_p=0.9,
)

print(tokenizer.decode(output_ids))
```

### Generation settings

-   `max_new_tokens`: maximum number of new tokens.
-   `temperature`: controls sampling randomness.
-   `top_p`: nucleus-sampling threshold.
-   `top_k`: optional cap on candidate tokens.
-   `repetition_penalty`: optional control for repeated tokens.

These settings do not repair a poorly trained model. Establish a fixed
evaluation configuration before comparing checkpoints.

### KV cache

A key/value cache stores attention keys and values from earlier tokens
so the model does not need to recompute them for every generated token.

KV caching improves autoregressive generation efficiency. It consumes
memory that grows with context length, layer count, batch size, and
KV-head dimensions. Verify cache correctness against non-cached
generation on short test prompts.

### Quantized inference

Quantization can reduce memory usage and improve deployment efficiency,
depending on hardware and runtime support.

Evaluate each quantized model for:

-   Output quality against the original checkpoint.
-   Memory use.
-   Tokens per second.
-   Load time.
-   Compatibility with the target runtime.

Keep the unquantized release artifact as the reference model.

------------------------------------------------------------------------

## 11. Evaluation

Evaluation must test actual behavior, not just training loss.

### Minimum evaluation suite

1.  Held-out validation loss and perplexity.
2.  Basic factual questions.
3.  Grammar and language quality.
4.  Short multi-turn conversation.
5.  Instruction following.
6.  Refusal and safe-response behavior where relevant.
7.  Repetition and degeneration tests.
8.  Prompt sensitivity.
9.  Latency and memory use.
10. Quantized-versus-original comparison, if quantization is offered.

Use a fixed test set and fixed decoding settings when comparing
checkpoints.

### Evaluation reporting

Every model report should include:

-   Model name and exact parameter count.
-   Model and tokenizer hashes.
-   Training dataset and token count.
-   Training steps and optimizer updates.
-   Validation metrics.
-   Evaluation prompts and results.
-   Hardware and inference runtime.
-   Precision / quantization format.
-   Known failures and limitations.

Do not publish cherry-picked generations as a benchmark.

------------------------------------------------------------------------

## 12. Deployment and hardware

Talos is intended to make useful AI more economically accessible. That
requires measuring the full operating cost, not just the cost of
training.

### Deployment considerations

-   Model weight memory.
-   KV-cache memory.
-   Runtime overhead.
-   CPU/GPU compatibility.
-   Concurrent request count.
-   Prompt length and output length.
-   Throughput and latency.
-   Power draw and cooling.
-   Model update and rollback process.

A smaller model can be cheaper to run, but only if it meets the
product's quality requirements. A model that requires repeated retries
or human correction may be more expensive in practice.

### Local hardware

The project has considered local training hardware with an RTX 3060
12GB-class GPU, 32GB system RAM, and an 8-core Ryzen CPU. This is a
potential small-scale development and experimentation machine, not a
realistic promise that a 1B model can be trained quickly at full scale
on one consumer GPU.

Use local hardware for:

-   Code development.
-   Data inspection and preprocessing.
-   Small smoke tests.
-   Inference experiments.
-   Small-model training.
-   Quantization and runtime tests.

For larger training, estimate memory and runtime from measured
throughput before committing to a run.

------------------------------------------------------------------------

## 13. Reproducibility and run manifests

Every meaningful training run should have a manifest. Example schema:

``` json
{
  "run_id": "argo-pretrain-YYYYMMDD",
  "model_name": "Argo",
  "repository": "Promethean-Studios/talos",
  "git_commit": "REPLACE_WITH_COMMIT_SHA",
  "model_config": "REPLACE_WITH_CONFIG_PATH",
  "parameter_count": null,
  "tokenizer_path": "REPLACE_WITH_TOKENIZER_PATH",
  "tokenizer_sha256": "REPLACE_WITH_HASH",
  "dataset_id": "REPLACE_WITH_DATASET_ID",
  "dataset_revision": "REPLACE_WITH_REVISION",
  "training_tokens": null,
  "validation_tokens": null,
  "sequence_length": null,
  "micro_batch_size": null,
  "gradient_accumulation": null,
  "learning_rate": null,
  "precision": "REPLACE_WITH_PRECISION",
  "optimizer": "REPLACE_WITH_OPTIMIZER",
  "scheduler": "REPLACE_WITH_SCHEDULER",
  "hardware": "REPLACE_WITH_HARDWARE",
  "started_at": "REPLACE_WITH_TIMESTAMP",
  "completed_at": null
}
```

Replace every placeholder with a measured value. `null` is preferable to
fabricated precision.

------------------------------------------------------------------------

## 14. Suggested repository organization

The exact repository structure must be checked against the live branch.
A clean target organization could look like:

``` text
talos/
  README.md
  docs/
    architecture.md
    data.md
    training.md
    inference.md
    evaluation.md
    troubleshooting.md
  configs/
    mini/
    argo/
  scripts/
    prepare_data.py
    train.py
    evaluate.py
    export.py
  talos/
    models/
    data/
    training/
    inference/
  tests/
  examples/
  checkpoints/          # normally git-ignored
  datasets/             # normally git-ignored
```

This is a proposed organizational model, not a claim that these paths
already exist.

Do not commit large checkpoints, private datasets, credentials, or
runtime outputs to the source repository unless the project has
explicitly chosen that storage strategy.

------------------------------------------------------------------------

## 15. Common mistakes to avoid

-   **Assuming the model name proves its size.** Count instantiated
    parameters.
-   **Assuming dataset labels prove token count.** Count actual
    serialized tokens.
-   **Changing tokenizers between runs.** Treat tokenizer identity as
    part of the checkpoint.
-   **Resuming incompatible checkpoints.** Validate architecture, data,
    and optimizer state.
-   **Using training loss as the only quality metric.** Evaluate
    generated behavior.
-   **Training too many epochs without checking generalization.** Watch
    validation and memorization.
-   **Treating precision and quantization as synonyms.** They solve
    different problems.
-   **Assuming a GPU can fit a model because the weights fit.** Training
    also needs gradients, optimizer state, and activations.
-   **Claiming long-context or coding ability without tests.** State
    limitations honestly.
-   **Inventing package commands.** Document only commands that exist in
    the current codebase.
-   **Overwriting the only good checkpoint.** Keep verified recovery
    artifacts.
-   **Changing multiple variables at once.** Controlled experiments make
    results interpretable.

------------------------------------------------------------------------

## 16. Release checklist

Before calling a Talos checkpoint a release:

-   [ ] Architecture and exact parameter count verified.
-   [ ] Tokenizer and special-token IDs verified.
-   [ ] Dataset provenance and licenses documented.
-   [ ] Actual training and validation token counts recorded.
-   [ ] Training config and repository commit recorded.
-   [ ] Training completed without unresolved numerical errors.
-   [ ] Checkpoint loads from a clean environment.
-   [ ] Inference works with the bundled tokenizer.
-   [ ] Repetition and degeneration tests pass.
-   [ ] Evaluation results are reproducible.
-   [ ] Quantized variants are evaluated separately.
-   [ ] Model card lists intended use and limitations.
-   [ ] Artifact hashes and release version recorded.
-   [ ] Previous stable release can be restored.

------------------------------------------------------------------------

## 17. Glossary

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Parameter                           A learned numerical value in the
                                      model

  Token                               An integer ID representing a piece
                                      of text

  Tokenizer                           Converts text to token IDs and back

  Vocabulary                          The set of token IDs the tokenizer
                                      can produce

  Context length                      Maximum input sequence length

  Hidden size                         Width of the model's internal
                                      representations

  Attention head                      A component that computes attention
                                      over tokens

  KV heads                            Key/value attention heads,
                                      potentially fewer than query heads

  FFN                                 Feed-forward network inside a
                                      Transformer layer

  Pretraining                         Initial next-token training over a
                                      broad corpus

  Fine-tuning                         Additional training for a narrower
                                      behavior or task

  Epoch                               One pass through the training
                                      dataset

  Step                                Usually one optimizer update;
                                      verify code semantics

  Micro-batch                         Per-device batch used for one
                                      forward/backward pass

  Gradient accumulation               Combining gradients across
                                      micro-batches before an update

  BF16 / FP16 / FP32                  Numerical formats used for
                                      computation

  Quantization                        Reducing weight precision for
                                      storage or inference

  Perplexity                          Exponential form of average
                                      token-level negative log-likelihood

  Checkpoint                          Saved model/training state

  Validation loss                     Loss on held-out data not used for
                                      gradient updates

  KV cache                            Stored attention keys and values
                                      used to speed generation
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 18. Source-of-truth policy

When this guide conflicts with the live implementation, use the
following order:

1.  Current code and tests on the target branch.
2.  Active model configuration and data manifests.
3.  Checkpoint metadata and tokenizer artifacts.
4.  Current README and maintained docs.
5.  This guide.
6.  Historical conversation notes and old experiment logs.

Update this guide whenever the architecture, tokenizer, data format,
training entry point, inference API, or release process changes.

**Do not turn a target into a fact. Do not turn an experiment into a
product claim.**
