http://localhost:8080/restpos/item/RAVA

http://localhost:8080/restpos/item/single/3




http://localhost:8080/restpos/SalesOrder/?sno='ON111UPDATE'

http://localhost:8080/restpos/SalesOrder/



http://localhost:8080/restpos/SalesOrder/
POST
{
    "id": 10,
    "orderDetails": [
      {
        "itemid": 1,
        "qty": 23,
        "price": 45.5
      },
      {
        "itemid": 2,
        "qty": 36,
        "price": 45.5
      }
    ],
    "orderNumber": "122NEW12"
  }

PUT- ????


___Purchase Order----
GET
http://localhost:8080/restpos/PurchaseOrder/single/1
http://localhost:8080/restpos/PurchaseOrder/?pno='D'

POST: http://localhost:8080/restpos/PurchaseOrder/

{
    "id": 1,
    "rate": 0,
    "orderDt": "2016-01-06",
    "deliveryDt": null,
    "qty": 0,
    "notes": null,
    "itemId": 0,
    "supId": 0,
    "orderNumber": "POSTMDT11"
  }


{
    "id": 1,
    "rate": 2.4,
    "orderDt": "2016-01-06",
    "deliveryDt": "2016-02-06",
    "qty": 10,
    "notes": "new Notes",
    "itemId": 11,
    "supId": 1,
    "orderNumber": "STMDT11"
  }





PUT: http://localhost:8080/restpos/PurchaseOrder/11
{
  "id": 11,
  "rate": 2.3,
  "orderDt": "2016-01-05",
  "deliveryDt": "2016-03-05",
  "qty": 10,
  "notes": "New Updated order",
  "itemId": 1,
  "supId": 10,
  "totAmt": 0,
  "orderNumber": "NEWDT11"
}






Item
Post witout Category
{
    "code": "JJEEBB",
    "name": "NEW1_6SWEET",
    "price": 12,
    "stock": 10000,
    "tax": 10,
    "discount": 20,
    "brandname": "BRAND N",
    "companyname": "Amma's grocery",
    "catalogue": "12 nla",
    "remarks": "ddddd 12",
    "updatedby": "MEME 121",
    "updatedone": " DONE 112",
    "discontinued": false,
    "reasondiscont": "1211"
}


Put without category
http://localhost:8080/restpos/item/2

{
    "id": 2,
    "code": "DDBB",
    "name": "SWEET",
    "price": 12,
    "stock": 3000,
    "tax": 10,
    "discount": 20,
    "brandname": "BRAND N",
    "companyname": "Amma's grocery",
    "catalogue": "12 nla",
    "remarks": "ddddd 12",
    "updatedby": "MEME 121",
    "updatedone": " DONE 112",
    "discontinued": false,
    "reasondiscont": "New Reason"
}

{
    "id": 2,
    "code": "DDBB",
    "name": "SWEET",
"price": 222,
    "stock": 3000,
    "tax": 10,
"discount": 20,
    "brandname": "BRAND N",
"companyname": "Amma's grocery"
}


--------------Supplier------------
POST: http://localhost:8080/restpos/sup/
 {
    "name": "SuppPosNew",
    "descp": "Postmanupplier111",
    "address1":"ADD1",
    "address2":"ADD2",
    "address3":"ADD3",
    "phone":"ph1",
    "phone2":"ph2"
  }


PUT:http://localhost:8080/restpos/sup/36
 {
    "name": "SuppPosNew",
    "descp": "oPostmanupplier111",
    "address1":"UADD1",
    "address2":"UADD2",
    "address3":"UADD3",
    "phone":"uph1",
    "phone2":"uph2"
  }





SalesOrder

http://localhost:8080/restpos/SalesOrder/

POST:http://localhost:8080/restpos/SalesOrder/
 {
    "totDis": 30,
    "orderDetails": [
      {
        "id": 66,
        "itemid": 4,
        "qty": 23,
        "price": 555
      },
      {
        "id": 67,
        "itemid": 6,
        "qty": 36,
        "price": 111
      }
    ],
    "orderNumber": "SS111",
    "orderDate": null
  }

PUT:http://localhost:8080/restpos/SalesOrder/98
{
  "id": 98,
  "totDis": 30,
  "orderDetails": [
    {
      "id": 66,
      "itemid": 4,
      "qty": 23,
      "price": 999
    },
    {
      "id": 67,
      "itemid": 6,
      "qty": 36,
      "price": 222
    }
  ],
  "orderDate": null,
  "orderNumber": "SS111"
}


