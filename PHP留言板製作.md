`<?php`

`//Declare`

`class Message{`
	`var $name;`
	`var $time;`
	`var $content;`
	
	`function __construct($n, $t, $c){`
		`$this->name = $n;`
		`$this->time = $t;`
		`$this->content = $c;`
	`}`
	
	`function show(){`
		`echo "Name:".$this->name."<br>";`
		`echo "Time:".$this->time."<br>";`
		`echo "Content:".$this->content."<br>";`
		`echo "--------------------------------";`
	`}`
`}`

`//Implement`

`$m = new Message("Xiao Chen","2017-06-11","I am Xiao Chen");`
`$m->show();`

`// echo "<br>";`
`// echo "+++++++++++++++++++++"."<br>";`
`// var_dump($m);`
`// echo "<br>"."+++++++++++++++++++++";`

`?>`