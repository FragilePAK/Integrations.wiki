Final Mile Order Tender
http://progisticsapi.agentgrid.net/_v1/api/FinalMileorder



This instance of the order tender doesn’t require information about the originator. When the FinalMile flag is set to false (or not present) , the API will calculate the nearest SP and insert this data in the order as the origin.

If the Ship too zipcode is invalid we will reply with error  “origin does not exist”.
It will also insert an ETA and  last mile notation records if data provided in the request.
 Fields  in the JSON request:
------------------------------------------------------------------
"ExpectedDropDate": "2019-12-24 05:04:56", 
 "Carrier": "Some Carrier", 
 "CarrierTracking": "ABC123",
------------------------------------------------------------------



Body:

```json
{
   "Orders":{
      "Order":[
         {
            "CustomerNumber":null,
            "PONumber":"000001",
            "SalesOrder":"NELSON130",
            "Email":"myorder@us-appliance.com",
            "LastMile":false,
            "ShipName":"MARIETTA MARCIN",
            "ShipAddress1":"11967 STATE HWY 42",
            "ShipAddress2":"",
            "ShipCity":"ELLISON BAY",
            "ShipState":"WI",
            "ShipZip":"95051",
            "ShipPhone":"5134704533",
            "ShipMobilPhone":"",
            "ShipEmail":"cre8frenaissancelady@yahoo.com",
            "ServiceLevel":"RoomofChoice",
            "PUWindowsStart":"2019-07-25 07:00:05.760",
            "PUWindowsEnd":"2019-07-25 17:00:05.760",
            "DLWindowsStart":"2019-07-25 07:00:05.760",
            "DLWindowsEnd":"2019-07-25 17:00:05.760",
            "ExpectedDropDate": "2019-12-24 05:04:56", 
    		"Carrier": "Some Carrier", 
    		"CarrierTracking": "ABC123",
            "FreightItems":[
               {
                  "Description":"FFSS2615TP WH",
                  "Quantity":1,
                  "Cartons":1,
                  "Value":1,
                  "Length":1,
                  "Width":1,
                  "Height":1,
                  "Cubes":1,
                  "Weight":293,
                  "Sku":"90090"
               }
            ],
            "Notes":[
               {
                  "Note":"THIS IS A TEST"
               }
            ]
         }
      ]
   }
}
```


Order Fields Description:

Each order can have multiple items.


Item Fields Collection :


(*) If not available include the field with a value of 1

Response:



Error responses (examples):




