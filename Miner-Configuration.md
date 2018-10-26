You can basically add every miner out there to work with MOAMiner. In order to do so, MOAMiner relies on configuration files. You can either create a new miner in the MOAMiner Software or you can create/copy/distribute the config files (you can also drag a config file into the Miner-List in MOAMiners Settings Window).

MOAMiner has native support for some APIs:

- CCMiner
- Claymore
- BMiner
- DSTM
- EWBF
- SGMiner
- XMRig

but also supports a generic JSON Interface to handle almost any API Queries which are based on JSON markup.

## Example File for ccMiner/tpruvot

```
<Miner moa ="0.5.0" supports="NVIDIA" key="ccminer_tpruvot-2.3.0" api="ccminer" version="2.3.0" active="1">
	<Name>CCMiner/tpruvot</Name>
	<CommandLine>-a $ALGO -o $STRATUM -u $USER -p $PASS --api-bind=$APIPORT -d $DLISTCOMMA</CommandLine>
	<DownloadUri>https://github.com/tpruvot/ccminer/releases/download/2.3-tpruvot/ccminer-2.3-cuda9.7z</DownloadUri>
	<ArchivePath></ArchivePath>
	<BinaryName>ccminer-x64.exe</BinaryName>
	<SupportedAlgorithms>
		<Algorithm key="phi2" params="" minercode=""></Algorithm>
		<Algorithm key="monero" params="" minercode=""></Algorithm>
		<Algorithm key="stellite" params="" minercode=""></Algorithm>
		<Algorithm key="graft" params="" minercode=""></Algorithm>
		<Algorithm key="cryptolight" params="" minercode=""></Algorithm>
		<Algorithm key="allium" params="" minercode=""></Algorithm>
		<Algorithm key="sonoa" params="" minercode=""></Algorithm>
		<Algorithm key="zr5" params="" minercode=""></Algorithm>
		<Algorithm key="wildkeccak" params="" minercode=""></Algorithm>
		<Algorithm key="veltor" params="" minercode=""></Algorithm>
		<Algorithm key="skein2" params="" minercode=""></Algorithm>
		<Algorithm key="s3" params="" minercode=""></Algorithm>
		<Algorithm key="phi1612" params="" minercode=""></Algorithm>
		<Algorithm key="penta" params="" minercode=""></Algorithm>
		<Algorithm key="myr-gr" params="" minercode=""></Algorithm>
		<Algorithm key="luffa" params="" minercode=""></Algorithm>
		<Algorithm key="fresh" params="" minercode=""></Algorithm>
		<Algorithm key="jackpot" params="" minercode=""></Algorithm>
		<Algorithm key="fugue256" params="" minercode=""></Algorithm>
		<Algorithm key="dmd-gr" params="" minercode=""></Algorithm>
		<Algorithm key="deep" params="" minercode=""></Algorithm>
		<Algorithm key="bmw" params="" minercode=""></Algorithm>
	</SupportedAlgorithms>
	<Environment>
	</Environment>
</Miner>
```

**Miner.supports**  
what type of device is supported by this miner. Can be "AMD","NVIDIA" or "BOTH"

**Miner.key**  
distinct id for this miner. Should follow the following convention: <miner-name>-<version> (all lowercase, whitespace="_" in name)

**Miner.version**  
Miner-Version of this configuration.

**Miner->Name**  
Display name of this miner

**Miner->CommandLine**  
CommandLine Prototype to call this miner. You can use variables to replace some common variables:

- $ALGO = Algorithm name (algorithm what is reported from pool)
- $STRATUM = The full stratum string
- $SCHEME = Stratum Scheme (example: stratum+tcp)
- $HOST = Hostname/Address of selected Pool/Algo
- $PORT = Port Number of selected Pool/Algo
- $USER = Username
- $PASS = Password
- $URIUSER = Username (URL-encoded to be used inside an URI)
- $URIPASS = Password (URL-encoded to be used inside an URI)
- $APIPORT = Assigned API Port Number
- $DLISTSPACE = Device List separated by space (example: 1 2 3 4 5)
- $DLISTCOMMA = Device List separated by comma (example: 1,2,3,4,5)
- $DLISTHEX = Device List String with Single-Digit in Hex. Used by claymore (example: 123456789ab)
- $DLISTMULTI = Device List with multiple \"-d\" parameters (example: -d 0 -d 1 -d 2)

**Miner->DownloadUri**  
Download the binaries. Usefull if you distribute just config files, the System will do the downloading automatically

**Miner->ArchivePath**  
Install from Archive. If you distribute the archives on your own, you can use this to let MOAMiner grab and install the archive from a shared location

**Miner->BinaryName**  
Name/Path of the miners executable INSIDE the archive. MOAMiner will download into "<moa>/bin/<miner-key>"; BinaryName is relative to this path

**Miner->SupportedAlgorithms**  
List of all Algorithms supported by this Miner. (If this list differs per GPU type, create distinct configs per type)

`<Algorithm key="phi2" params="" minercode=""></Algorithm>`  

**Algorithm.key**  
Algorithm as it is known by the selected pool

**Algorithm.params**  
Additional CommandLine Arguments when using this algorithm

**Algorithm.minercode**  
algorithm name used by the miner (optional). Example: Pool reports profits for equihash144 but the miner needs to get called with "144_5" - set this field to "144_5" which results in a miner-specific mapping

**Miner->Environment**  
List of Environment Variables to set before calling the miner

## genericJSON

The genericJSON API let's you add any miner which communicate in JSON format. MOAMiner will need to query some values, you ave to configure in a distinct Settings Block:

(example: castxmr)

```
<APISettings style="http" format="json">
		<Request>/</Request>
		<Path to="accepted">shares/num_accepted</Path>
		<Path to="rejected">shares/num_rejected</Path>
		<Path to="hashrate" multiplier="0.001">devices/$GPUINDEX/hash_rate</Path>
	</APISettings>
```

**APISettings.style**  
"http" or "tcp"

**APISettings.format**  
json (no other formats allowed yet)

**APISettings->Request**  
Query-String for this API

**APISettings->Path**  
the path information to find the related field in the JSON response. Arrays are targeted by using the index as node name. (example: miners/0/field gets the first entry in miners array)

**APISetting->Path.multiplier**  
you can set a multiplier for the read hashrate. Not every miner is sending H/s, but MOAMiner expects H/s - so set the multiplier so the result is H/s