![Namit Lakhchowra — Machine learning experiments and writing](./header.svg?v=6d65f1b)

I build small models to study what they learn. When does a model start to generalize? And when does it take a shortcut?

### [Grokking modular division](https://github.com/namitlakhchowra/grokking-reproduction)

I trained a two-layer Transformer on half of the division equations modulo 97 and tested it on the other half. In one unseeded run, it reached **99.96% validation accuracy** after a million updates.

[See the training curves ↗](https://github.com/namitlakhchowra/grokking-reproduction/blob/main/results/figure1_adam_no_wd/figures/grokking_curves.png)

### More experiments

| Project | Experiment |
| :--- | :--- |
| [Simplicity bias](https://github.com/namitlakhchowra/simplicity-bias-experimentation) | When two features disagree, how much more accurate must a complex feature be before a network picks it over a simple one? [Read the study](https://github.com/namitlakhchowra/simplicity-bias-experimentation/blob/main/writeup.pdf) |
| [Mini-DeepSeekMath](https://github.com/namitlakhchowra/Mini-DeepSeekMath) | I implemented GRPO from scratch in PyTorch and used LoRA to fine-tune a 0.5B Qwen model on math problems. [Walk through the algorithm](https://namitlakhchowra.github.io/spoonfeeding-policy-gradients-to-grpo/) |

### Writing

[How DeepSeek-R1 trains reasoning](https://namitlakhchowra.github.io/deepseek-r1/) · [All posts ↗](https://namitlakhchowra.github.io/)
