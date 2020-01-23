### Auto suggest usage

`<simpleselect v-bind:voptions="field1['vautosuggest']" v-bind:vplaceholder="'Select City'" v-bind:vselected="field1['value']" v-on:selected="field1['value']=$event" ></simpleselect>`
`<pre v-text="field1['value']" ></pre>`

### Use component in vue app

`var app = new Vue({                 `
	`el:"#app",`
	`data:{`
		`"field1": {`
			`"value": {`
			`},`
			`"vautosuggest":{`
				`"api_url":"?",  // if not provided, default_list is used. `
				`"api_params": { // required if api_url is provided`
					`"action": "search_cities",`
					`"key": "#SEARCH_KEYWORD#",`
					`"extra": "extra",`
				`},`
				`"api_method": "POST",   // GET/POST  . `
				`"api_content-type": "query", // json/query .  if post , content-type: application/json or application/x-www-form-url-encoded, default json `
				`"data": {`
					`"search_field": "city",  // what field to search in input data`
					`"unique_field": "id", // optional. to filter repeated results.						`
					`"multi_column": false,   // optional to display multiple columns `
					`"columns": { `
						`"state": "State",   // input field name and respective column heading`
					`},`
				`},`
			`}`
		`},`

		`"field2": {`
			`"value": {"city":"Guntakal","state":"Andhra Pradesh","id":18},		// value populated`
			`"vautosuggest":{`
				`"api_url":"?",  // if not provided, default_list is used. `
				`"api_params": { // required if api_url is provided`
					`"action": "search_cities",`
					`"key": "#SEARCH_KEYWORD#",`
					`"extra": "extra",`
				`},`
				`"api_method": "POST",   // GET/POST  . `
				`"api_content-type": "query", // json/query .  if post , content-type: application/json or application/x-www-form-url-encoded, default json `
				`"data": {`
					`"search_field": "city",  // what field to search in input data`
					`"unique_field": "id", // optional. to filter repeated results.						`
					`"multi_column": false,   // optional to display multiple columns `
					`"columns": { `
						`"state": "State",   // input field name and respective column heading`
					`},`
				`},`
				`"default_list": [  // default list to show before keyword search`
					`{"city":"Guntakal","state":"Andhra Pradesh","id":18},`
					`{"city":"Guntur","state":"Andhra Pradesh","id":19},`
					`{"city":"Hindupur","state":"Andhra Pradesh","id":20},`
					`{"city":"Jaggaiahpet","state":"Andhra Pradesh","id":21},`
					`{"city":"Jammalamadugu","state":"Andhra Pradesh","id":22},`
					`{"city":"Kadapa","state":"Andhra Pradesh","id":23},`
					`{"city":"Kadiri","state":"Andhra Pradesh","id":24},`
					`{"city":"Kakinada","state":"Andhra Pradesh","id":25},`
					`{"city":"Kandukur","state":"Andhra Pradesh","id":26},`
					`{"city":"Kavali","state":"Andhra Pradesh","id":27},`
					`{"city":"Kovvur","state":"Andhra Pradesh","id":28},`
					`{"city":"Kurnool","state":"Andhra Pradesh","id":29},`
					`{"city":"Macherla","state":"Andhra Pradesh","id":30},`
					`{"city":"Machilipatnam","state":"Andhra Pradesh","id":31},`
					`{"city":"Madanapalle","state":"Andhra Pradesh","id":32},`
					`{"city":"Mandapeta","state":"Andhra Pradesh","id":33},`
					`{"city":"Markapur","state":"Andhra Pradesh","id":34},`
					`{"city":"Nagari","state":"Andhra Pradesh","id":35},`
					`{"city":"Naidupet","state":"Andhra Pradesh","id":36},`
				`]`
			`}`
		`},`

	`}`
`});`
