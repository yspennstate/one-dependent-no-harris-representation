# A 1-dependent sequence with no Harris recurrent Markov representation

Yitzchak Shmalo, December 2026.

DOI: https://doi.org/10.5281/zenodo.24865933

Berbee and Bradley asked, and Bradley recorded as Question 6 of his 2005 survey of strong mixing conditions, whether
there is a strictly stationary ψ-mixing, or even 1-dependent, sequence that is not an instantaneous function of any
strictly stationary Harris recurrent Markov chain. The paper answers this in the 1-dependent form: it constructs a
strictly stationary 1-dependent sequence with values in [0,1] that is not equal in law to (f(Y_k)) for any strictly
stationary irreducible real Markov chain Y and Borel function f. Earlier examples of Berbee and Bradley (1984) and
Bradley (1993) are ψ*-mixing with fast rates but are not m-dependent.

The proof has two parts. Every strictly stationary irreducible real Markov chain has a small set, and from it a block
length h such that every finite-valued Borel function of h consecutive states takes the same value on two consecutive
blocks with positive probability. The sequence is the independent product, over L ≥ 1, of layers built from L
interleaved copies of the 1-dependent 4-coloring of Holroyd and Liggett, each color split into L additive shares
modulo 4 and spread over L consecutive times; the product is encoded into one real variable by base-5 digits. A
function of h consecutive terms recovers a coloring whose values on consecutive blocks always differ.

## Files

- `main.tex`, `main.pdf`: the paper.

## License

Text: CC BY 4.0.
