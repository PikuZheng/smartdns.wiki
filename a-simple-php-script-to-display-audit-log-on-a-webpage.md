```
<?php
require_once ('china-ip-ranges-ipv4.php');

$domains=array();

$myfile = fopen('smartdns/log/audit.log', 'r') or die('Unable to open file!');
while(!feof($myfile)){
	$line=fgets($myfile);
	if(strpos($line,'type 1,')){
		preg_match("/query (.*?),/",$line,$domain);
		preg_match("/result (.*)/",$line,$ip);
		if ($ip[1]!=''){
			$ip_one=preg_split("/,/",$ip[1]);
		}else{
			$ip_one=[''];
		}
	//	$domain_main=array_reverse(preg_split("/\./",$domain[1]));
	//	$domains[$domain_main[1].'.'.$domain_main[0]]=$ip_one[0];
		$domains[$domain[1]]=$ip_one[0];
	}
}
fclose($myfile);

//$domains=array_unique($domains);

foreach ($domains as $domain=>$ip){
	$ischina=ischinaip(sprintf('%u',ip2long($ip)) , $domain);
	echo  $domain.' - '.$ip.' - '.$ischina. '<br>';
}

function ischinaip($target,$domain_full){
	global $ip_range;
	$low=0;
	$high=count($ip_range)-1;
	while ($low<=$high){
		$mid=floor(($low+$high)/2);
		if($target>=$ip_range[$mid]['left'] && $target<=$ip_range[$mid]['right']){
			return 'china';
		}
		if($target<$ip_range[$mid]['left']){
			$high=$mid-1;
		}
		if($target>$ip_range[$mid]['left']){
			$low=$mid+1;
		}
	}
	
	$domain_main=array_reverse(preg_split("/\./",$domain_full));
	return 'oversea';
}
```

其中 china-ip-ranges-ipv4.php 为记录了国内 ip （转为数值后）的有序数组，形如
```
$ip_range=array(
0 =>array("left"=> 16844800, "right"=> 16845055),
1 =>array("left"=> 16909312, "right"=> 16909567),
2 =>array("left"=> 17301760, "right"=> 17302015),
3 =>array("left"=> 17303552, "right"=> 17303807),
4 =>array("left"=> 17563648, "right"=> 17825791),
5 =>array("left"=> 18350080, "right"=> 18874367),
```