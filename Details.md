# DETAILS

The DETAILS API allows you to retrieve listing details from n49.ca using a known existing business ID.

## Request

**Properties**

|**Property**|	**Value**|
|------------|-----------|
|Method	|GET|
|URL	|data-api.n49.ca/businesses/details |


**Parameters**

|Name	|Description	|Example|
|-------|---------------|-------|
|api_key| API Key provided by n49.ca | |
|bID | Business ID returned by n49 in search results. |	888303|


# Response

**Status Codes**

|Status Code	|Condition	|Example Cause|
|---------------|-----------|-------------|
|200 |OK	|The response contains the listing details.|	 
|400 |BAD REQUEST	|You are unable to decode the request.	| 
|404 |NOT FOUND	|The specified listing does not exist on your site.|	 
|5xx |SERVER ERROR	|Temporary error -- try again later.	Server outage, etc.|


**Body**

The DETAILS response is a JSON document containing detailed information for the requested listing.

Fields with no value: Unless otherwise noted, please we'll return null for fields that do not have a value, instead of leaving them blank or omitting them from the response.

|Field		|Description|
|-------|-----------|
|id	|The bID for the listing|
|status |Status of the listing. AVAILABLE: This listing is available and can be claimed. ACTIVE: You have already claimed this listing. BLOCKED: The listing has an existing relationship with n49.ca and may not be claimed.|
|name| The name of the listing returned|
|address |The street address of the result listing|
|address2	|Address line 2 for the result listing|
|sublocality	|The sublocality (e.g., neighborhood or district) of the result listing|
|city	|The city of the result listing|
|state	|The state, region, or province of the result listing|
|zip	|The ZIP or postal code of the result listing|
|countryCode	|The country of the result listing (ISO 3166-1 alpha-2 code)|
|phone	|The primary phone number of the listing. For international numbers, this number reflects how the number is dialed within the country (i.e., no country code or punctuation).|
|url	|The URL where the listing’s details page can be viewed|
|rating	|The current rating for the listing this is out of 10|
|total_reviews	|The total number of reviews for the listing|
|categories	|The categories of the result listing. Includes the cIDs of the categories in the response.|
|website	|The website associated with the result listing|
|description	|The business description associated with the result listing|
|photos	|Array of photos associated with the result listing. Elements in the array are simply a URL to the photo. |
|yearEstablished	|The year that the location opened (e.g., 1982)|
|specialOfferMessage	|The "message" portion of the specialOffer if there is one|
|specialOfferUrl	|The "URL" portion of the specialOffer if there is one|
|contact_email	|The email address that consumers can use to contact a location representative|
|latitude	|The latitude portion of the business's coordinates (for mapping purposes)|
|longitude	|The longitude portion of the business's coordinates (for mapping purposes)|
|video	|The URL of the business's videos|
|payment_options |A list of payment methods that the business accepts.|
|twitter	|The business's Twitter username|
|facebook	|The URL of business's Facebook Page|


#Examples

{
  "id": 567482,
  "name": "Yext",
  "address": "75 9th Avenue",
  "address2": "7th Floor",
  "sublocality": null,
  "city": "New York",
  "state": "NY",
  "zip": "10011",
  "countryCode": "US",
  "phone": "2126518966",
  "url": "http://www.partnersite.com/profile/567482",
  "rating": 3.5,
  "total_reviews": 22,
  "categories": [
    {
      "id": 547803,
      "name": "Listing Management"
    },
    {
      "id": 242383,
      "name": "Business Services"
    }
  ],
  "website": "http://www.yext.com",
  "description": "Yext is the company behind PowerListings.",
  "photos": [
    {
      "url": "http://www.partnersite.com/photos/438294872",
      "width": 640,
      "height": 480
    },
    {
      "url": "http://www.partnersite.com/photos/43824322",
      "width": 320,
      "height": 320
    }
  ],
  "yearEstablished": "2006",
  "specialOfferMessage": "Sample Sale Til Christmas!", 
  "specialOfferUrl": "http://www.merchant.com",
  "contact_email": "info@yext.com",
  "latitude": 40.741959,
  "longitude": -74.004855,
  "video": "http://www.youtube.com/watch?v=0-fLpUAVgXk",
  "payment_options": [
    "American Express",
    "Discover",
    "MasterCard",
    "Visa"
  ],
  "twitter": "yext",
  "facebook": "http://www.facebook.com/yextinc"
}