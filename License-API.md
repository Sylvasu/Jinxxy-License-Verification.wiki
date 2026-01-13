Jinxxy has a license API. But unlike webstores like Gumroad, it doesn't have an endpoint to just check if a key is valid for a certain product. 
To validate a license key, we need to do the following:

- Retrieve the License's ID using the License Key
- Retrieve the information associated with the License
- Use the data retrieved to cross reference whether the key is valid and associated with the specified product.

## Retrieve License ID.
We can use the API endpoint [List Licenses](https://api.creators.jinxxy.com/v1/docs#tag/licenses/GET/licenses) to get the ID of the License.

Here is a python example:
```py
import requests

license_key = 'yourKey' #This should be your license key

data = requests.get(
    "https://api.creators.jinxxy.com/v1/licenses", #Specified endpoint for license retrieval.
    headers={
    "x-api-key": "your_api_key" #Enter your JINXXY API key in this field.
    },
    params={
    "short_key": f"{license_key}", # Makes it so that the data associated with the key provided is retrieved.
    }
    
)
responseDat = data.json()
print(responseDat['results'][0]['id']) # Get ID from the data retrieved

```
Now we have a variable, `responseDat`, that we can use to the information provided to retrieve license information.


## Retrieve License Information.
We can use the API endpoint [GetLicense](https://api.creators.jinxxy.com/v1/docs#tag/licenses/GET/licenses/{id}) to get the license information required for verification.

Here is a python example:
```py
lisenceCheck = requests.get(
    f"https://api.creators.jinxxy.com/v1/licenses/{responseDat['results'][0]['id']}", # Send request with License ID we got in the previous step
    headers={
    "x-api-key": f"your_api_key" # Replace this with your Jinxxy API key
    }
)
licenseJSON = lisenceCheck.json() # Convert retrieved data to json format
print(licenseJSON) # Print Retrieved License data associated with the key
print(licenseJSON['inventory_item']['item']['id']) #Print product ID associated with the License Key
```

## Use our requested data to Verify
Now that we have all the data we need about the license key, we can use it to verify if its associated with our product!

Here is a another example of how we can verify:
```py
product_id = 123456789 # This is to represent your product ID
if product_id == int(licenseJSON['inventory_item']['item']['id']): #Compares the ID of the product associated with the short key, and the desired product's key
    print("License is valid")
else:
    print("License is invalid")
```

I hope this helps! It took me a while to figure out, because the API docs aren't the most clear. Hope this makes it more clear for everyone else.

You can see fully working [examples](https://github.com/Sylvasu/Jinxxy-License-Verification/tree/main/Examples) of verification as a python script and a discord bot. 