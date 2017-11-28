# Authentication (TOKEN)
The first step to access ALL.INF API is make an authentication with a valid user. This user will be check with his availability and rules. 
The API URL is **https://api.allinf.com.br/apirequest**, for this URL a POST over HTTP needs to be sent, as a REST SERVICE (JSON).

## Authentication payload:
`[
  {
    "action": "authentication",
    "login": "admin@allinf.com.br",
    "pass": "allinf"
  }
]`

## Authentication response:
`[
{
		"api_invalid_token":false,
		"api_status":true,
		"api_data":
			{
				"user_info":
					{
						"is_admin":true,
						"business_unities":
							[
								{
									"legal_id":"24.875.399/0001-12",
									"address":"Praça Silvio Romero, 55 - São Paulo - SP - Brasil",
									"name":"Headquarter",
									"logo":"allinf_logo.png",
									"id":"e8d67e58-f8bf-4011-a9b1-81f923216ddf"
								},
							],
						"password":"202cb962ac59075b964b07152d234b70",
						"selected_business_unity":"",
						"organization_id":"bce94086-51e4-4feb-851b-685dbaf83ef8",
						"active":true,
						"attributes":
							{
								"business_unities":
									[
										"e8d67e58-f8bf-4011-a9b1-81f923216ddf"
									],
								"id_people":"bec89bca-8e19-4be4-9223-c258380ed053"
							},
							"id":"2a228426-e5a1-45ee-8ca9-74e91f750ae7",
							"login":"admin@allinf.com.br",
							"organization_file_server":"https://file.allinf.com.br"
			},
			"user_token":"df8e4f75c7444d3f7a1efd187d239bd9"
		}
	}
]`

The response contains information about USER and BUSINESS UNITIES (as previous defined on ALL.INF Manager).
To consume other resources from API, the TOKEN attribute is mandatory for each request.