In this tutorial, we will show a typical flow of an RTL design starting from synthesis all the way to test pattern generation and scan chain insertion.

We will use the `s27` design which could be found in  [RTL/ISCAS_89/s27.v](https://github.com/Cloud-V/Fault/blob/master/RTL/ISCAS_89/s27.v).

## Assumptions
We assume you've installed Fault or using the Docker container.

We also assume you've cloned the current repository and you are using it as your current working directory.

## Synthesis

The first step is to generate a synthesized netlist for the `s27` module and we will use the `synth` command with the following options:
<br />

``
	fault synth -l <liberty-file>  -t <top-module-name> -o <output-netlist-path> <RTL-design-path> 
``
<br />

* `-l` : specifies the path to the liberty file of the standard cell library to which the RTL design is to be mapped to. This can be omitted, where osu035 will be used instead.

* `-t`: specifies the top module of the design. If no top module is specified, the first module is assumed to be top.

* `-o`: specifies the path of the output netlist. In this example, we will use the default path which is  `Netlists/ + <module-name> + .netlist.v`

To generate the synthesized netlist, run : 

```
	fault synth -t s27  RTL/ISCAS_89/s27.v
```

This will run a yosys-based synthesis script and it will generate a flattened netlist in the default path at `Netlists/s27.netlist.v`.


## Netlist Cutting
Since the `s27` module contains sequential elements, performing netlist cutting is necessary for fault site simulations. 
```
	fault cut -o <output-cut-netlist-path> <flattened-netlist-path> 
```

To generate the cut netlist, run: 

```
	fault cut Netlists/s27.netlist.v
```

This will expose all the internal flip-flops as input and output ports and it will generate the cut netlist in the default path at:  `Netlists/s27.netlist.v.cut.v `

The cut netlist is then used for performing fault simulations in the next step. 

## Fault Simulations

There are two options for performing fault simulations: either by generating the test vector set using an internal RNG or by providing the test vector set as an input to the simulator. 

#### 1) Using Internal RNGs
In this option, test vectors are generated internally by a random number generator.
The test vectors could be simulated incrementally such that the size of the set is increased if sufficient coverage isn't met. This is done by the following options: 

```
fault -v <initial TV count> -r <increment> -m <minCoverage> --ceiling <TV count ceiling> -c <cell models> <netlist> 
```

* `-v`: Number of the initially generated test vectors.

* `-m`: Minimum coverage percentage that should be met by the generated test vectors. 

* `-r`: Increment in the test vector count if minimum coverage isn't met.

* `--ceiling`: Ceiling  for the number of generated test vectors. If this number is reached, simulations are stopeed regardless of the coverage.

* `-g`: Type of the random number generator. Currently, two generators are supported: Swift system RNG and LFSR.
* `-c`: The cell models to use for simulations. Again, can be omitted, where osu035 will be used automatically.


In this example, we will use a minimum coverage of `95%` and an increment of `50` and an initial test vector set size of `100` and a ceiling of `1000` test vectors. 

The cell models file is also passed as an input using `-c` option. <br />

To run the simulations, invoke the following:

```
	fault -v 100 -r 50 -m 95 --ceiling 1000 Netlists/s27.netlist.v.cut.v
```

This will generate the coverage at the default path:
`Netlists/s27.netlist.v.cut.v.tv.json`.

#### 2) Input TV Set

You could also run fault simulations for an input test vector set provided in json format. The json file should follow the following template:  

```json
{
  "inputs": [
     {
      "name": "",
      "from": ,
      "to": ,
      "polarity": "input" ,
      "ordinal": ,
     },
  ],
  "vectors":[
     [["+", 0], ["+", 1], ["+", 1]],
     [["+", 0], ["+", 0], ["+", 1]],
     [["+", 1], ["+", 1], ["+", 1]]
  ]
}
```
Inputs are defined in a json array in which each port object contains five attributes: `"name"` specifies the port name, `"from"` and `"to"` specify the start and the end of the port width, `"polarity"` is always set to "input",   and `"ordinal"` specifies the order of the input ports.  
An example json file could be found at [s27.v.tv.json](https://github.com/Cloud-V/Fault/blob/master/RTL/ISCAS_89/s27.v.tv.json).

To run fault simulations with an input TV set, invoke the following:

```
	fault --tvSet RTL/ISCAS_89/s27.v.tv.json Netlists/s27.netlist.v.cut.v 
```
The simulations could also be constrained by specifying the ceiling, increment in TV count, and minimum coverage: 

```
	fault --ceiling 100 -r 10 -v 10 -m 90 --tvSet RTL/ISCAS_89/s27.v.tv.json Netlists/s27.netlist.v.cut.v
```
## Compaction

`Compact` option is used to reduce the size of the test vector generated in the previous step while maintaining the same coverage. 

```
	fault compact -o <output-compacted-json> <coverage-json>
```
To run compact, invoke: 

```
fault compact Netlists/s27.netlist.v.cut.v.tv.json
```

This will generate the compacted test vector set which is output in the default path at:  `fault compact Netlists/s27.netlist.v.cut.v.tv.json.compacted.json`

## Scan Chain Insertion

`Chain` performs scan chain insertion through the netlist's internal flip-flops. It has the following options: 

```
	fault chain -i <inputs-to-ingnore> --clock <clk-signal> --reset <rst-signal> -l <liberty-file> -c <cell-models-file> -o <path-to-chained-netlist> <flattened-netlist-path>
```

* `-i`: Specifies the inputs to ignore (if any)
* `--clock`: Clock signal name which is automatically added to the ignored inputs.
* `--reset`: **Asynchronous** Reset signal name which is also automaticallyadded to the ignored inputs.
	* `--activeLow`: If your reset is active low, also include this flag.
* `-l`: specifies the path to the liberty file of the standard cell library. osu035 will once again be used if omitted.
* `-c`: cell models file to verify the scan chain integrity. osu035 will, yet again, be used if this option is omitted.
* `-o`: path of the chained netlist.


The chained netlist could be generated by running:

```
fault chain --clock CK --reset reset Netlists/s27.netlist.v
```

This will generate the chained netlist at the default path: 
`Netlists/s27.netlist.v.chained.v`

***