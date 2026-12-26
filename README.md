# py3dbp-blood: a port of the Python library py3dbp in Blood

py3dbp-blood is an independent port of part of the Python library [py3dbp](https://github.com/enzoruiz/3dbinpacking) 1.1.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: packing boxes into bins in three dimensions. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/algorithms.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Packer.pack` with all its options, and `Bin` and `Item` with their volumes, weights and `string`

**Limits:** `Bin.put_item` and `Packer.pack_to_bin` can not be called on their own. Sizes must stay below 2,147,483,648 units of the last decimal, which is 2,147,483 with the usual three decimals, and there can be 9 decimals at most.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/py3dbp-blood.git
cd py3dbp-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("py3dbp")
```

## Tests

3 tests in Blood, and 293 cases with the same result as the original. The port refused 26 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Pack an order of 40 boxes into 4 bins | 59 | 0.615 | 96 times faster |
| Pack the 9 boxes of the README into 7 bins | 3.29 | 0.185 | 18 times faster |
| Pack 150 boxes into a crate | 1,106 | 4.35 | 254 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can py3dbp-blood replace the Python library py3dbp?

Only for the part it covers: `Packer.pack` with all its options, and `Bin` and `Item` with their volumes, weights and `string`. `Bin.put_item` and `Packer.pack_to_bin` can not be called on their own. Sizes must stay below 2,147,483,648 units of the last decimal, which is 2,147,483 with the usual three decimals, and there can be 9 decimals at most. For input it does not cover it stops with an error. You build it yourself, and importing py3dbp still loads the original.

### Is py3dbp-blood faster than py3dbp?

In the main task (Pack an order of 40 boxes into 4 bins) this project measured 59 ms for the original and 0.615 ms for the Blood version, which is 96 times faster. No measured task was slower.

### Does py3dbp-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
