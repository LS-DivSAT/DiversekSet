# DiversekSet

This is our reimplemented version of *DiversekSet*: Generating diverse solutions in sat.

## How to Obtain *DiversekSet*:

Our reimplemented version of *DiversekSet* is [public avaliable on GitHub](https://github.com/LS-DivSAT/DiversekSet).
To obtain *DiversekSet*, user may use `git clone` to get a local copy of the GitHub repository:

```sh
git clone https://github.com/LS-DivSAT/DiversekSet.git
```

## Instructions for Building *DiversekSet*:

*DiversekSet* is built on top of [Maple](https://github.com/shaowei-cai-group/relaxed-sat/blob/main/codes/maple/MapleLCMDistChronoBT-DL-v2.1.zip). To build *DiversekSet*, user may use `starexec_build` directly:

```sh
./starexec_build
```

## Instructions for Running *DiversekSet*:

After building *DiversekSet*, users may run it with the following command:

```sh
./DiversekSet [CNF_PATH] <optional_parameters>
```

For the required parameters, we list them as follows.

| Parameter | Allowed Values | Description |
| --- | --- | --- |
| \<positional\> | string | path of the input CNF file |

For the optional parameters, we list them as follows.

| Parameter | Allowed Values | Default Value | Description | 
| --- | --- | --- | --- |
| `-rnd-seed` | integer | `1` | random seed |
| `-samples` | integer | `10` | number of samples to generate |

The full command to run *DiversekSet* is listed as following:

```sh
./DiversekSet <cnf> -samples=<int> -rnd-seed=<seed>
```

## Reference

Nadel, A.: Generating diverse solutions in sat. In: Proceedings of the 14th Interna-
tional Conference on Theory and Application of Satisfiability Testing. p. 287–301.
SAT’11, Springer-Verlag, Berlin, Heidelberg (2011)
