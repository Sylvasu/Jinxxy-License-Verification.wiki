Jinxxy has a license API. But unlike webstores like Gumroad, it doesn't have an endpoint to just check if a key is valid for a certain product. 
To validate a license key, we need to do the following:

- Retrieve the License's ID using the License Key
- Retrieve the information associated with the License
- Use the data retrieved to cross reference whether the key is valid and associated with the specified product.

# Retrieve License ID.
We can use the API endpoint [List Licenses](https://api.creators.jinxxy.com/v1/docs#tag/licenses/GET/licenses) to get the ID of the License.

Here is a python example:
```py
import requests

license_key = 'yourKey'

data = requests.get(
    "https://api.creators.jinxxy.com/v1/licenses",
    headers={
    "x-api-key": "your_api_key"
    },
    params={
    "short_key": f"{license_key}",
    }
    
)
responseDat = data.json()
print(responseDat['results'][0]['id'])

```