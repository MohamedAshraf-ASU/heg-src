# HEG: A Threshold-Free Gibbs Sampler for High-Efficiency Patterns in Transaction Databases

**Cite:** *"Ashraf, M., Maghawry, E., Abdelkader, T., Ismail, R. M. (2026). HEG: A threshold-free Gibbs sampler for high-efficiency patterns in transaction databases. In: 2026 7th International Conference on Computing and Informatics (ICCI). IEEE."* (to appear — the published reference and the PDF will be added here once available)

High-efficiency pattern mining (HEPM) ranks patterns by their efficiency, the ratio of the utility they deliver to the investment they require. This makes its results directly actionable when cost, budget, or an environmental footprint matters. Existing HEPM algorithms are exact miners that require a minimum efficiency threshold to bound the search space. A suitable threshold is hard to set in advance, and both the runtime and the number of returned patterns grow sharply as it is lowered. This paper presents HEG, a Gibbs sampler that draws a user-chosen number of patterns with probability proportional to a power of their efficiency, without any threshold. A focus exponent is proposed to concentrate the draws on the most efficient patterns, and bridge states are proposed to make the chain irreducible over any database without altering the distribution of the recorded patterns. On five benchmark datasets and a real grocery dataset with category-level carbon costs, HEG matches the exact target distribution on an enumerable subproblem and converges with a single default setting. Moreover, its runtime does not depend on any threshold, whereas that of state-of-the-art exact miners grows sharply as the threshold is lowered. In large search spaces, HEG obtains high-efficiency patterns up to 898 times faster than exact miners, which must enumerate every qualifying pattern. In a case study, HEG recovers the ten most carbon-efficient bundles, none of which are among the twenty highest-revenue pairs, supporting its use in sustainable consumption analytics.

## Content

| File | Description |
|---|---|
| `HEG.java` | The HEG sampler. |
| `DatasetsHEP/` | The five benchmark databases of the paper and their investment values. |
| `toy_data.txt`, `toy_inv.txt` | The example database of the paper (Example 1). |
| `XP_Output/` | The patterns sampled from the example database (see Usage). |

## Input format

Each database is a text file in SPMF format, one transaction per line, with three fields separated by `:`

```
items: transaction utility: utility of each item
1 3 7: 26: 5 8 13
```

Utilities can be decimal numbers. Each database is accompanied by a file `<name>_investmentValues.txt` giving the investment of every item, one item per line; every item of the database needs a positive investment:

```
1 3731
3 455
7 10283
```

The two files of the database `foodmart` are therefore `DatasetsHEP/foodmart.txt` and `DatasetsHEP/foodmart_investmentValues.txt`. Lines that start with `#`, `%` or `@` are ignored.

## Usage

Compile once, then run:

```
javac HEG.java
java HEG <database> <investments> <output> [options]
```

Every option can be left out. The defaults are the settings of the paper, except the seed, which is random unless given.

| Option | Meaning | Default |
|---|---|---|
| `--beta` | focus exponent β: patterns are drawn with probability proportional to Eff(P)^β | 2 |
| `--max-length` | maximum pattern length M (2 to 8); patterns with 2 to M items are sampled | 5 |
| `--samples` | number of sampled patterns N | 6000 |
| `--burn-in` | number of first sweeps B that are discarded | 600 |
| `--bridge` | bridge factor c: the bridge states weigh λ = c^β; 0 removes them | 0.1 |
| `--seed` | random seed; the same seed gives the same sample | a random seed, printed after the run |

To check a run on new data, run four chains with different seeds and check that R-hat, computed on the log-efficiency of the draws, is below 1.01 and that the chains share their top patterns. If not, increase `--samples`, and if the top patterns stay rare, raise `--beta` in steps of 0.5. To explore more broadly, lower `--beta` toward 1. Keep `--bridge 0.1`, and lower it if most sweeps end in a bridge state, a share that HEG prints after each run.

Example 1 of the paper (β = 2, M = 3):

```
java HEG toy_data.txt toy_inv.txt XP_Output/toy_samples.txt --max-length 3 --samples 10000 --burn-in 1000 --seed 1
```

The patterns {1,2}, {1,3}, {2,3} and {1,2,3} have exact probabilities 0.353, 0.314, 0.259 and 0.074. With `--samples 200000` (same seed and burn-in), their shares among the sampled patterns are 0.351, 0.312, 0.262 and 0.074.

A chain of the paper's experiments (Foodmart, default settings, seed 1):

```
java HEG DatasetsHEP/foodmart.txt DatasetsHEP/foodmart_investmentValues.txt XP_Output/foodmart_s1.txt --seed 1
```

Its 6,000 sampled patterns include 1,485 distinct patterns, and their median efficiency is 10.875; so a given seed reproduces the same chain.

## Output

The output file holds one line per sampled pattern, in the order of the draws: the pattern's items in increasing order, then its efficiency.

```
1 3 #EFFICIENCY: 4.4
1 2 #EFFICIENCY: 4.666666666666667
```

A pattern appears once per draw, so its share of the lines estimates its probability, and the sequence of efficiencies serves for convergence checks such as R-hat and the effective sample size. The folder of the output file is created if it does not exist. After the run, HEG prints the seed, the number of sweeps, and the share of the sweeps after the burn-in that ended in a bridge state; such sweeps record no pattern.

HEG can also be called from Java code:

```java
HEG heg = new HEG("DatasetsHEP/foodmart.txt", "DatasetsHEP/foodmart_investmentValues.txt");
HEG.Result r = heg.sample(2.0, 5, 6000, 600, 0.1, 1L,   // beta, M, N, burn-in, bridge factor, seed
        (items, efficiency) -> System.out.println(java.util.Arrays.toString(items) + " " + efficiency));
```

## Datasets

`DatasetsHEP/` holds Chess, Mushroom, BMS, Foodmart and Retail in the SPMF utility format [1], with the investment values distributed with the HEPMiner code [2]. The grocery dataset of the case study is derived from the dunnhumby "The Complete Journey" files and is not redistributed here.

## Requirements

A Java Development Kit, version 8 or later; no other library. The paper's experiments used Java 22.

## License

This project is released under the GNU General Public License v3.0 (see `LICENSE`).

[1] Fournier-Viger, P., Lin, J. C.-W., Gomariz, A., Gueniche, T., Soltani, A., Deng, Z., Lam, H. T. (2016). The SPMF open-source data mining library version 2. In: Machine Learning and Knowledge Discovery in Databases (ECML PKDD 2016), LNCS 9853, 36-40. Springer.

[2] Zhang, X., Chen, G., Song, L., Gan, W., Song, Y. (2023). HEPM: High-efficiency pattern mining. Knowledge-Based Systems, 281, 111068.
