# 4-Bit Arithmetic Logic Unit (ALU) — CSE-211

A 4-bit Arithmetic Logic Unit (ALU) designed and simulated in **Logisim-evolution (v5.0.0)** with status flags, master enable control, a real-time hex display, and an accumulator register.

## Team Members & Course Info
- **Course:** CSE-211
- **Course Teacher:** Md. Sabbir Hosen Mamun
- **Presenters:**
  - MD Masrif Hassan Akash — 250002122
  - Israt Jahan Rimjhim — 251002085

## Operations (3-Bit Opcode)
| Opcode | Operation | Description |
| :--- | :--- | :--- |
| `000` | AND | Bitwise AND of A and B |
| `001` | OR | Bitwise OR of A and B |
| `010` | XOR | Bitwise XOR of A and B |
| `011` | NOT | Bitwise inversion of A |
| `100` | ADD | 4-bit binary addition (A + B) |
| `101` | SUB | 4-bit binary subtraction (A - B) |
| `110` | SHR | Logical shift right on A |
| `111` | SHL | Logical shift left on A |

## Additional Features
- **Overflow & Borrow Flags:** LED indicators for carry-out beyond 4 bits and borrow on subtraction.
- **Master Enable:** 1-bit control switch to enable or lock the output.
- **Hex Display:** Real-time hexadecimal readout (`0–F`).
- **Accumulator Register:** 4-bit D flip-flop-based register triggered by a manual `Save` button.

## How to Run
1. Install **Logisim-evolution (v5.0.0)**.
2. Open the main `.circ` circuit file from this repository.
3. Set `Enable = 1`, enter 4-bit inputs `A` and `B`, select a 3-bit `Opcode`, and optionally press `Save` to store the result.
