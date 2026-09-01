<html><head></head><body><h1>Talos</h1><p><strong>Talos</strong> is an open-source foundation language-model project developed by <strong>Promethean Studios</strong>.</p><p>The project is built around a prototype-first approach: establish a small, verifiable model and training stack first, then progressively scale the architecture, data pipeline, inference system, and optimization techniques.</p><blockquote><p><strong>Current focus:</strong> Talos Mini — the ~254K parameter tiny prototype.</p></blockquote><hr><h2>Project Status</h2>
Component | Status
-- | --
Core transformer architecture | 🟢 Complete
Tiny model configuration | 🟢 Complete
Tokenizer | 🟢 Verified
Training pipeline | 🟢 Verified
GPU / Google Colab support | 🟢 Verified
Memory-bounded data pipeline | 🟢 Verified
KV-cache inference | 🟢 Verified
Benchmarking | 🟢 Implemented
Real-corpus training | 🟡 Next milestone
Talos Mini MVP | 🟡 Final validation

<p>These numbers are hardware-specific and should not be treated as universal performance guarantees.</p><hr><h1>Development Roadmap</h1><h2>Phase 1 — Core Model</h2><p><strong>Status: Complete</strong></p><ul><li><p>Transformer architecture</p></li><li><p>Attention</p></li><li><p>Normalization</p></li><li><p>Feed-forward networks</p></li><li><p>RoPE</p></li><li><p>KV cache</p></li><li><p>MoE infrastructure</p></li><li><p>Model configurations</p></li><li><p>Core tests</p></li></ul><hr><h2>Phase 2 — Tokenizer</h2><p><strong>Status: Complete</strong></p><ul><li><p>Byte-level BPE</p></li><li><p>Training tools</p></li><li><p>Special tokens</p></li><li><p>Vocabulary mapping</p></li><li><p>Tiny vocabulary configuration</p></li><li><p>Regression testing</p></li><li><p>Unicode testing</p></li><li><p>Lossless round-trip verification</p></li></ul><hr><h2>Phase 3 — Data Pipeline</h2><p><strong>Status: Complete</strong></p><ul><li><p>Dataset readers</p></li><li><p>Processing</p></li><li><p>Deduplication</p></li><li><p>Contamination handling</p></li><li><p>Dataset mixing</p></li><li><p>Sharding</p></li><li><p>Downloading</p></li><li><p>Streaming</p></li></ul><hr><h2>Phase 4 — Tiny Training</h2><p><strong>Status: Mostly complete</strong></p><ul><li><p>Synthetic training</p></li><li><p>Loss reduction verification</p></li><li><p>Determinism</p></li><li><p>CUDA support</p></li><li><p>Colab support</p></li><li><p>Streaming training</p></li><li><p>Memory validation</p></li></ul><h3>Next milestone</h3><p><strong>Train Talos Mini on a real corpus.</strong></p><hr><h2>Phase 5 — MVP Validation</h2><p><strong>Status: In progress</strong></p><p>The MVP validation checklist:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Model builds</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Tokenizer works</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Tokenizer regression tests pass</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Training loop works</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Tiny model learns</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> CUDA support works</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Streaming data path works</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> RAM usage is bounded</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> KV-cache inference works</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Benchmarks exist</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Automated tests pass</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Real-corpus training</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Checkpoint save/reload validation on real training</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Real-data inference evaluation</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> MVP results documented</p></li></ul><hr><h1>Repository Structure</h1><pre><code class="language-text">talos/
├── configs/
│   └── presets.py
│
├── data/
│   ├── readers.py
│   ├── processors.py
│   ├── dedup.py
│   ├── contamination.py
│   ├── mixer.py
│   ├── writers.py
│   ├── tokenized.py
│   └── setup/
│
├── inference/
│   └── generate.py
│
├── model/
│   ├── config.py
│   ├── gpt.py
│   ├── attention.py
│   ├── moe.py
│   ├── norm.py
│   └── ...
│
├── tokenizer/
│   ├── model.py
│   ├── train.py
│   ├── pre_tokenize.py
│   └── ...
│
├── training/
│   └── synthetic.py
│
├── examples/
│   ├── tiny_train.py
│   └── run_inference.py
│
├── tools/
│   ├── benchmark.py
│   └── measure_memory.py
│
├── tests/
│   ├── test_training.py
│   ├── test_tokenizer_regression.py
│   ├── test_streaming.py
│   ├── test_inference.py
│   └── test_benchmark.py
│
├── notebooks/
│   └── talos_colab_train.ipynb
│
└── benchmarks/
</code></pre><hr><h1>Running Talos</h1><h2>Clone</h2><pre><code class="language-bash">git clone https://github.com/Promethean-Studios/talos.git
cd talos
</code></pre><h2>Install</h2><p>Install the project's Python dependencies according to the repository configuration.</p><h2>Run the tiny training test</h2><pre><code class="language-bash">python examples/tiny_train.py --steps 200 --seq 64 --batch 4
</code></pre><h2>Run inference</h2><pre><code class="language-bash">python examples/run_inference.py
</code></pre><h2>Run the test suite</h2><pre><code class="language-bash">python -m pytest -q
</code></pre><h2>Run benchmarks</h2><pre><code class="language-bash">python tools/benchmark.py
</code></pre><hr><h1>Design Philosophy</h1><p>Talos is developed using a <strong>prototype-first</strong> methodology.</p><p>Large language models require enormous computational resources, making it impractical to discover fundamental software bugs only after scaling.</p><p>Talos therefore follows:</p><pre><code class="language-text">Tiny prototype
      ↓
Automated verification
      ↓
Real-data validation
      ↓
Optimization
      ↓
Scaling
      ↓
Large-model experiments
</code></pre><p>Every major subsystem should be independently testable before it becomes part of a larger training run.</p><p>This approach is intended to make failures cheaper, debugging easier, and scaling more reliable.</p><hr><h1>Future Research</h1><p>Potential future directions include:</p><h3>Scaling</h3><ul><li><p>Larger dense models</p></li><li><p>Mixture-of-Experts scaling</p></li><li><p>Larger context windows</p></li><li><p>Distributed training</p></li></ul><h3>Efficiency</h3><ul><li><p>Quantization</p></li><li><p>KV-cache optimization</p></li><li><p>Expert offloading</p></li><li><p>CPU/RAM/SSD memory hierarchies</p></li><li><p>FlashAttention</p></li><li><p>Activation checkpointing</p></li></ul><h3>Data</h3><ul><li><p>Larger corpora</p></li><li><p>Improved deduplication</p></li><li><p>Dataset quality scoring</p></li><li><p>Data mixture optimization</p></li><li><p>Contamination detection</p></li></ul><h3>Evaluation</h3><ul><li><p>Language modeling benchmarks</p></li><li><p>Reasoning evaluation</p></li><li><p>Code evaluation</p></li><li><p>Long-context evaluation</p></li><li><p>Generation quality</p></li><li><p>Training efficiency</p></li></ul><hr><h1>Contributing</h1><p>Contributions are welcome.</p><p>When contributing to Talos:</p><ol><li><p>Keep changes focused.</p></li><li><p>Add tests for new functionality.</p></li><li><p>Avoid weakening existing tests to make a change pass.</p></li><li><p>Prefer deterministic tests where practical.</p></li><li><p>Document architectural changes.</p></li><li><p>Benchmark performance-sensitive changes.</p></li><li><p>Verify memory behavior for data-pipeline changes.</p></li></ol><p>For substantial architectural changes, open an issue or discussion before implementation.</p><hr><h1>License</h1><p>Talos is released under the <strong>MIT License</strong>.</p><p>See <a href="https://chatgpt.com/blob/main/LICENSE"><code inline="">LICENSE</code></a> for the complete license text.</p><hr><h1>Promethean Studios</h1><p>Talos is an open-source research project developed under <strong>Promethean Studios</strong>.</p><p>The long-term goal is to explore accessible, efficient, and scalable AI systems while keeping the underlying development process reproducible and transparent.</p><hr><blockquote><p><strong>Build small. Prove it works. Then scale.</strong></p></blockquote><p><strong>Talos — Promethean Studios</strong></p></body></html>
