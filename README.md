# PE102

Simple approach based on cross products, but uses no sorts at all :D

# Puzzle Solutions

## Verification & Decryption

### `main.py.age`
- **Code SHA-256:** `dc3934ccb737bfa7bb72cbc4d5328ca645516824d2c2fb51edfa491df839aaac`
  - Verify (after decryption): `python -c "import hashlib, pathlib; print(hashlib.sha256(pathlib.Path('main.py').read_bytes()).hexdigest())"`
- **Decrypt (Author Only):** `age -d -o main.py main.py.age`
