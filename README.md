# Quantum data compression: from Shannon to Schumacher

Course project (M.Sc. Mathematical Engineering, Politecnico di Milano, A.Y. 2025/26),
by **Eleonora Banterle** and **Manuela Benini**, advisor Prof. Maurizio Magarini.

The [report](report/Quantum_Data_Compression_report.pdf) reviews classical data compression (typical sequences,
Shannon's source coding theorem) and its quantum counterpart (typical subspace, Schumacher's theorem). The
[notebook](quantum_data_compression.ipynb) implements in Qiskit the explicit example worked out in the report:
compressing blocks of three qubits into two.

## The example

A source emits the non-orthogonal states |0⟩ and |+⟩ with probability 1/2 each.

| | Value |
|---|---|
| Shannon entropy of the labels, H(X) | 1 bit per symbol |
| Eigenvalues of the source state ρ = ½\|0⟩⟨0\| + ½\|+⟩⟨+\| | (2 ± √2)/4 ≈ 0.854, 0.146 |
| von Neumann entropy S(ρ) | ≈ 0.60 qubits per symbol |

Since 3 · S(ρ) ≈ 1.8 < 2, a block of 3 qubits can be compressed into 2:

1. **Diagonalise.** R<sub>y</sub>(−π/4) on each qubit maps the eigenbasis of ρ onto the computational basis.
2. **Typical subspace.** The four eigenstates with at most one "unlikely" factor, |000⟩, |001⟩, |010⟩, |100⟩,
   carry about 94% of the weight of ρ<sup>⊗3</sup>.
3. **Encode.** A permutation U<sub>f</sub> swaps |100⟩ ↔ |011⟩, so every typical state has q<sub>2</sub> = |0⟩,
   and q<sub>2</sub> is discarded.
4. **Decode.** Bob adds a fresh ancilla in |0⟩, applies U<sub>f</sub><sup>†</sup> and rotates back with R<sub>y</sub>(π/4).

![Circuit](figures/circuit.png)

## Result

The protocol keeps an **average fidelity of 0.911** while discarding one of the three qubits, i.e. halving the
Hilbert space dimension. The fidelity depends on how much of each emitted sequence lies in the typical subspace
(0.93 or 0.89).

![Fidelity for each emitted sequence](figures/fidelity.png)

The fidelities are computed exactly from density matrices (`qiskit.quantum_info`), not estimated from shots.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook quantum_data_compression.ipynb
```

or open the notebook in Google Colab and run `!pip install qiskit qiskit-aer pylatexenc` first.

## References

- B. Schumacher, *Quantum coding*, Phys. Rev. A 51, 2738 (1995).
- R. Jozsa, B. Schumacher, *A new proof of the quantum noiseless coding theorem*, J. Mod. Opt. 41, 2343 (1994).
- M. M. Wilde, *Quantum Information Theory*, 2nd ed., Cambridge University Press (2017).
- M. A. Nielsen, I. L. Chuang, *Quantum Computation and Quantum Information*, Cambridge University Press (2010).
