You can add your own pools as long as MOAMiner knows how to communicate with the pool API. In order to work with MOAMiner, the pool needs to send profit estimates - that's why it relies on known APIs. There should be no problem adding any yiimp based pool to the system.

Currently supported APIs:

- yiimp
- miningpoolhub
- nicehash

A basic pool configuration file looks like this (MiningPoolHub Example):

## MiningPoolHub Example

```
<Pool moa ="0.5.0" key="miningpoolhub" active="1">
	<Name>MiningPoolHub</Name>
	<Website></Website>
	<BaseUrl></BaseUrl>
	<API key="miningpoolhub">
		<Status>https://miningpoolhub.com/index.php?page=api&amp;action=getautoswitchingandprofitsstatistics</Status>
		<Wallet>https://bitcoin.miningpoolhub.com/index.php?page=api&amp;action=getuserbalance&amp;api_key=$SRES1</Wallet>
	</API>
	<Regions>
		<Region code="asia">Asia</Region>
		<Region code="europe">Europe</Region>
		<Region code="us-east">US East</Region>
	</Regions>
	<Settings>
		<Username>Worker.Username</Username>
		<Password>x</Password>
		<Region>europe</Region>
		<Trust>100</Trust>
		<iRes1>0</iRes1>
		<sRes1></sRes1>
	</Settings>
</Pool>
```

Be sure to always edit the settings to your own credentials! As you can see, MOAMiner needs the URL for Profit Querying and for Pool Balance Querying as well. In this example, MiningPoolHub needs an API-Key for reading the Pool Balance and this will be stored in Settings.sRes1 (other Pool-APIs may use the value in this field for different purposes)

## AHashPool Example (yiimp general)

```
<Pool moa ="0.5.0" key="ahashpool" active="1">
		<Name>AHashPool</Name>
	<Website></Website>
	<BaseUrl>$ALGO.mine.ahashpool.com</BaseUrl>
	<API key="yiimp">
		<Status>https://www.ahashpool.com/api/status</Status>
		<Wallet>https://www.ahashpool.com/api/wallet/?address=$USERNAME</Wallet>
	</API>
	<Settings>
		<Username>Wallet - your wallet</Username>
		<Password>c=BTC,ID=NOX</Password>
		<Region></Region>
		<Trust>90</Trust>
		<iRes1>0</iRes1>
		<sRes1></sRes1>
	</Settings>
</Pool>
```

Yiimp Pools are pretty straight forward to configure, just be sure to configure your password field to reflect the Coin for auto-exchange. the "ID" in the password field will reflect your miner name displayed on the pool. Normally you fill these settings in MOAMIner and the software will care for those things on it's own.

Pool-Key should always match the filename, so AHashPool Configuration must be named "pool.ahashpool.xml"