# Optimizers from Scratch

Writing optimizers myself in PyTorch to understand how they work.

## AdamW
Implemented in `adamw.ipynb` as a subclass of `torch.optim.Optimizer`.

- **Momentum** tracks the recent direction of the gradients.
- **RMSProp scaling** adjusts each step to the usual gradient size.
- **Weight decay** shrinks the weights directly, separately from the gradients.

With `weight_decay=0`, it behaves as Adam.

## Test
I trained two identical small linear models for 10 steps on the same
data, one with my AdamW and one with `torch.optim.AdamW`.
The final weights matched (`torch.allclose`).

## Next
Muon.
