Bibdata information about holdings is retrieved from the url defined by the bibdata_base in the config/requests.yml .  **For local development change ALL bibdata_base setting to your local copy**

The data is also cached in the Rails Cache for 24 hours.  To get the system to retrieve a new version you must clear the rails cache
```
rails c
Rails.cache.clear
```