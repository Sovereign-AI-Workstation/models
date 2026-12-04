# CPU agent at 128k (draft, nothing applied)

`ollama-cpu.service` (127.0.0.1:11435) already exists: Ansible role
`ollama_cpu`, DynamicUser, no GPU, read-only store, pinned to six cores
(`AllowedCPUs=6-11,18-23`). The CPU agent already uses it via
`claude-local-cpu.sh`. So this folder only adds what is missing.

## Problems found on the live instance

- `MemoryHigh=8G` / `MemoryMax=12G` is far too small for an 18 GB model
  plus KV cache: status showed 7.9G used at the 8G high mark and 23.8G swap.
- `OLLAMA_NUM_PARALLEL=2` makes llama-server run `-c 131072 -np 2`, i.e. two
  64k slots, not one 128k window.
- KV cache is f16 (no `OLLAMA_KV_CACHE_TYPE`), twice the q8_0 size used on
  the GPU instance.

## Files

- `ollama-cpu-override.conf`: raises memory limits, one slot, q8_0 KV cache.
- `gemma4-26b-128k.Modelfile`: 128k variant of the 64k model.

## Apply (after review, via the Ansible role)

The CPU instance's store is read-only, so create the model through the GPU
instance (a create does not load the model, so VRAM is unaffected):

```bash
OLLAMA_HOST=127.0.0.1:11434 ollama create gemma4-26b-128k -f gemma4-26b-128k.Modelfile
sudo install -D -m 0644 ollama-cpu-override.conf /etc/systemd/system/ollama-cpu.service.d/10-agent-128k.conf
sudo systemctl daemon-reload && sudo systemctl restart ollama-cpu
```

## Then point the CPU script at it

`claude-local-cpu.sh` validates that `LH_NUM_CTX` equals the model's
`num_ctx`, so run it as:

```bash
OLLAMA_MODEL=gemma4-26b-128k LH_NUM_CTX=131072 ./claude-local-cpu.sh
```

or change its two defaults.

## Caveats

- Restarting `ollama-cpu` unloads its models, including the CPU agent's.
- Prompt processing on six cores is slow at 100k tokens.
- Keep an eye on `free -g` after a large prompt, then tune the limits.
