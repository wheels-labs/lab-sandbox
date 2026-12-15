# lab-sandbox

A plain Linux VM, to try anything: one VM with Ubuntu 26.04, 2 CPUs and 2 GiB of memory, on a
network of its own. It can reach the internet, and nothing else at home.

```bash
wheels lab start sandbox        # a session called sandbox-00, ready in about 20 seconds
wheels lab shell sandbox-00     # you're in; sudo works
wheels lab pause sandbox-00     # frees the memory; start brings it back
wheels lab destroy sandbox-00
```

Give a session a name with `--name demo`. See [wheels](https://github.com/wheels-labs/wheels)
for how to set it up.

[`lab.yaml`](lab.yaml) says what the lab is made of. Check it with `wheels lab check .`
It is written in `wheels/v1alpha2`, which `wheels` reads from v0.2.0 on.
