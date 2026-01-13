Jinxxy has a license API. But unlike webstores like Gumroad, it doesn't have an endpoint to just check if a key is valid for a certain product. 
To validate a license key, we need to do the following:

- Retrieve the License's ID using the License Key
- Retrieve the information associated with the License
- Use the data retrieved to cross reference whether the key is valid and associated with the specified product.