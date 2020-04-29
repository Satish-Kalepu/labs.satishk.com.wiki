Welcome to the labs.satishk.com wiki!

* AWS SNS HTTP request catch *

``
<?php
	$fp = fopen("temp_catch_sns_event.log", "a");
	fwrite($fp, "------------" . date("Y-m-d H:i:s") . "\n");
	fwrite($fp, print_r( $_GET, true) );
	fwrite($fp, print_r( $_POST, true) );
	if( $_SERVER['REQUEST_METHOD'] == "POST" ){
	$input_data = file_get_contents('php://input');
		fwrite($fp, print_r( $input_data, true) );
	}
	fwrite($fp, print_r( $_SERVER, true) );	
	fwrite($fp, "\n\n" );
?>
``
