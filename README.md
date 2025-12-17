# Phantom Logs Challenge - Solution

## Results

| Metric | Value |
|--------|-------|
| Verified Transactions | 186 |
| Corrupted/Phantom Transactions | 114 |
| **Total Amount** | **50155.37** |

## Challenge Overview

The challenge involved recovering transaction data from encrypted log files, filtering out corrupted ("phantom") entries using integrity verification.

### Part 1: Integrity Check (Base62 Verification)

Each transaction in `manifest.csv` has a `verification_hash`. To verify integrity:

1. Take the transaction ID (e.g., `TXN-S0s`)
2. Encode to UTF-8 bytes
3. Convert bytes to big-endian integer
4. Encode integer as Base62 string

```python
BASE62_ALPHABET = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"

def encode_base62(txn_id):
    utf8_bytes = txn_id.encode("utf-8")
    big_endian_int = int.from_bytes(utf8_bytes, byteorder="big")
    # Convert to Base62...
```

If `calculated_hash != verification_hash` → transaction is corrupted/phantom.

### Part 2: XOR Decryption

**Secret Key Discovery:** The decryption key was hidden in `server_room.png` EXIF metadata:

```
Make                : Aperture Science
Model               : GlaDOS_v1.09
Software            : System_Key: GlaDOS
```

The XOR cipher key is **`GlaDOS`** (a Portal video game reference).

**Decryption Algorithm:**

```python
def xor_decrypt(data, key="GlaDOS"):
    key_bytes = key.encode("utf-8")
    return bytes([b ^ key_bytes[i % len(key_bytes)] for i, b in enumerate(data)])
```

Decrypted `.dat` files contain JSON:

```json
{"id": "TXN-S0s", "amount": 436.09, "status": "verified"}
```

## Solution Pipeline

```
manifest.csv ──┐
               ├──► Integrity Check (Base62) ──► Valid TXNs ──► XOR Decrypt ──► Sum Amounts
logs/*.dat ────┘                                     │
                                                     ▼
                                              Corrupted TXNs (114)
```

## Files

- `phantom_logs_dec25/manifest.csv` - Transaction manifest with verification hashes
- `phantom_logs_dec25/logs/*.dat` - XOR-encrypted transaction files
- `phantom_logs_dec25/server_room.png` - Contains decryption key in EXIF metadata
- `phantom_total.txt` - Final result: 50155.37

