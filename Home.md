Welcome to the AmazonIotService wiki!     

API List


1. Get All Things.   
`Url:/api/things`.   
`Response:{
    "things": [
        {
            "thingName": "Green_Lights01",
            "thingTypeName": "Light",
            "attributes": {
                "color": "green"
            },
            "version": 7
        }
    ]
}

2. Update Thing Attribute.    
`Url:/api/things/{thingName}`.   
`Request body:     
{
	"attribute":"value"
}`
