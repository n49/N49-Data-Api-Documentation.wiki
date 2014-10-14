# SEARCH

The n49 SEARCH API allows partners to search n49 for existing listings. The SEARCH API response will match the search results on n49.ca

## Request
**Properties**

| **Property** | **Value**                         |
|--------------|-----------------------------------|
| Method       | GET                               |
| URL          | data-api.n49.ca/businesses/search |

**Parameters**

|Name	|Required?	|Description	|Example|
|-------|---------------|---------------|-------|
|name	|No	        | Business name	|"Yext" |
|address	|No	|Street address to search	|"75 9th Ave"|
|address2	|No	|Address line 2 to search	|"7th Floor"|
|sublocality	|No	|Sublocality (e.g., neighborhood or district) in which to search	|"pos. Lesnoe"| 
|city	|No	|City in which to search	|"New York"|
|state	|No	|State, region, or province in which to search. Abbreviations are used for some countries (see Supported Countries).	|"NY" , "NSW" (Australia)|
|zip	|No	|ZIP or postal code in which to search	|"10011" , "K8N5W6" (Canada)|
|countryCode	|No	|Country in which to search (ISO 3166-1 alpha-2 code). See Supported Countries for valid values.	"GB" (United Kingdom)|
|latlng	|No	|Latitude/longitude to center the search	|-33.8670522,151.1957362|
|radius	|No	|Radius to search (in meters). Default value is 2500.	1600|
|phone	|No	|Location's phone number. For international numbers, this number reflects how the number is dialed within the country (i.e., no country code or punctuation).	|"2126518966"|
NOTE: A valid search consists of phone and countryCode only, name and latlng, or name and address fields. At a minimum, you must support phone and countryCode queries and name and latlng queries.

# Response

**Body**

A JSON document containing a list of result listings. Includes all listings that match the query.

Each result contains the following fields:

|Field	|Description|
|-------|-----------|
|id	| N49 ID for the result| 
|listing status    |	Status of the listing (see back to field in the Listing format)|
|name	   	|The name of the result listing.|
|address           | The street address of the result listing.|
|address2	|Address line 2 for the result listing|
|sublocality	|The sublocality (e.g., neighborhood or district) of the result listing|
|city		|The city of the result listing|
|state	|  for US and CA	The state, region, or province of the result listing|
|zip	|The ZIP or postal code of the result listing. Contac t the Implementation team for valid formats.|
|countryCode	|The country of the result listing (ISO 3166-1 alpha-2 code). See Supported Countries for valid values.|
|latitude	|The latitude of the result listing|
|longitude	|The longitude of the result listing|
|phone		|The primary phone number of the listing. For international numbers, the number should match how a person within the country would dial it (i.e., no area code or punctuation).|
|url		|The URL where the listing’s details page can be viewed|

# Examples

    {
    id: "888303",
    status: "AVAILABLE",
    name: "N49.ca",
    address: "505 Eglinton Ave. W",
    address2: "Suite 402",
    state: "ON",
    sublocality: "Forest Hill (and Forest Hill Village)",
    city: "Toronto",
    zip: "M5N 1B1",
    countryCode: "CA",
    latitude: "43.7034153225",
    longitude: "-79.4135378393",
    phone: "4163852433",
    url: "http://www.n49.ca/biz/n49ca/on/toronto/505-eglinton-ave-w/"
    },

If no results are found, we'll return an empty list:

`[]`

We suggest you attempt to search first by phone number, then name / location if that fails to return the results you're looking for.