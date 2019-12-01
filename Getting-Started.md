## Getting Started



### Contents

* [Installation](#Installation)
	* [Docker Image](#Docker-Image)
* [Tutorial](#Tutorial)
	* [Synthesis](#Synthesis)
	* [Netlist Cutting](#Netlist-Cutting)
	* [Fault Simulations](#Fault-Simulations)
	* [Compaction](#Compaction)
	* [Scan Chain Insertion](#Scan-Chain-Insertion)


***

### Installation

In order to install Fault, you have two options: installing Fault's docker image or building from source. The docker installation will install all the dependencies, thus it is faster and easier. 

#### Docker Image

In order to proceed with this installation, you have to have docker installed. For instructions on how to install docker, check [Docker.](https://docs.docker.com/install/linux/docker-ce/ubuntu/) 

After installing docker, run the following command which will install fault's docker image. 

```sh
docker run -tiv `pwd`:`pwd` -w `pwd` --rm cloudv/fault:latest fault -V
```

To avoid typing ```docker run -tiv `pwd`:`pwd` -w `pwd` --rm cloudv/fault:latest fault``` every time fault is invoked, you could add an alias in your bash profile as follows: 

```sh
alias fault='docker run -tiv `pwd`:`pwd` -w `pwd` --rm cloudv/fault:latest fault'
```

Then, you can invoke fault's options, by directly typing ```fault```. For example, invoking fault's version would be :

```
fault -V
```

***

### Tutorial


In this tutorial, we will show a typical flow of an RTL design starting from synthesis all the way to test pattern generation and scan chain insertion.

We will use the ``cache_coherence`` design which could be found in  [``RTL/Seq/cache_coherence.v``](https://github.com/Cloud-V/Fault/blob/master/RTL/Seq/cache_coherence.v).

#### Synthesis

The first step is to generate a synthesized netlist for the ``cache_coherence`` module and we will use the ``synth`` command with the following options:
</br>

``
	fault synth -l <liberty-file>  -t <top-module-name> -o <output-netlist-path> <RTL-design-path> 
``
</br>
* ``-l`` : specifies the path to the liberty file of the standard cell library to which the RTL design is mapped to. In this example, we are using the osu035 SCL which is available in [``Tech/osu035/osu035_stdcells.lib``](https://github.com/Cloud-V/Fault/blob/master/Tech/osu035/osu035_stdcells.lib).


* ``-t``: specifies the top module of the design. If no top module is specified, the first module is assumed to be top.

* ``-o``: specifies the path of the output netlist. In this example, we will use the default path which is  ``Netlists/ + <RTL-design-path> + .netlist.v``

To generate the synthesized netlist, run : 

```
	fault synth -l Tech/osu035/osu035_stdcells.lib -t cache_coherence RTL/Seq/cache_coherence.v
```

This will run a yosys-based synthesis script and it will generate a flattened netlist in the default path at :  ``Netlists/RTL/ISCAS_89/s27.v.netlist.v``.


#### Netlist Cutting


Since the ``cache_coherence`` module contains sequential elements, performing netlist cutting is necessary for fault simulations. 
```
	fault cut -o <output-cut-netlist-path> <flattened-netlist-path> 
```

To generate the cut netlist, run: 

```
	fault cut  Netlists/RTL/Seq/cache_coherence.v.netlist.v
```

This will expose all the internal flip-flops as input and output ports and it will generate the cut netlist in the default path at:  ```Netlists/RTL/ISCAS_89/s27.netlist.v.cut.v```

The cut netlist is then used for generating test patterns in the next step. 



#### Fault Simulations


The test vectors could be generated incrementally such that the size of the set is increased if sufficient coverage isn't met. This is done by the following options: 

```
fault -v <initial TV count> -r <increment> -m <minCoverage> --ceiling <TV count ceiling> -c <cell models> <netlist> 
```

* ``-v``: Number of the initially generated test vectors.

* ``-m``: Minimum coverage percentage that should be met by the generated test vectors. 

* ``-r``: Increment in the test vector count if minimum coverage isn't met.

* ``--ceiling``: Ceiling  for the number of generated test vectors. If this number is reached, simulations are stopeed regardless of the coverage.



In this example, we will use a minimum coverage of ``95%`` and an increment of ``50`` and an initial test vector set size of ``100`` and a ceiling of ``1000`` test vectors. 

The cell models file is also passed as an input using ``-c`` option. </br>

To run the simulations, invoke the following:

```
	fault -v 100 -r 50 -m 95 --ceiling 1000 -c Tech/osu035/osu035_stdcells.v Netlists/RTL/Seq/cache_coherence.v.netlist.v.cut.v
```

This will generate the coverage at the default path:  ``Netlists/RTL/Seq/cache_coherence.v.netlist.v.cut.v.tv.json``.



#### Compaction

``Compact`` option is used to reduce the size of the test vector generated in the previous step while maintaining the same coverage. 

```
	fault compact -o <output-compacted-json> <coverage-json>
```
To run compact, invoke: 

```
fault compact Netlists/RTL/Seq/cache_coherence.v.netlist.v.cut.v.tv.json
```

This will generate the compacted test vector set which is output in the default path at:  ``fault compact Netlists/RTL/Seq/cache_coherence.v.netlist.v.cut.v.tv.json.compacted.json``

#### Scan Chain Insertion

``Chain`` performs scan chain insertion through the netlist's internal flip-flops. It has the following options: 

```
	fault chain -i <inputs-to-ingnore> --clock <clk-signal> --reset <rst-signal> -l <liberty-file> --verifyWith <cell-models-file> -o <path-to-chained-netlist> <flattened-netlist-path>
```

* ``-i``: specifies the inputs to ignore.
* ``--clock``: clk signal name which is added to the ignored inputs
* ``--reset``: reset signal name which is added to the ignored inputs
* ``-l``: liberty file path
* ``--verifywith``: cell models file to verify the scan chain integrity.
* ``-o``: path of the chained netlist.


The chained netlist could be generated by running:

```
fault chain --clock clk --reset reset -l Tech/osu035/osu035_stdcells.lib --verifyWith Tech/osu035/osu035_stdcells.v Netlists/RTL/Seq/cache_coherence.v.netlist.v
```

This will generate the chained netlist at the default path: 
``Netlists/RTL/Seq/cache_coherence.v.netlist.v.chained.v``


***