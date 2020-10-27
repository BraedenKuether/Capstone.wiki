The API of choice for collecting data for the project is IEX Cloud. 

For general information

* https://iexcloud.io/docs/api/

For python we will be using pyEX as a wrapper around the API calls.

For pyEX information

* https://pyex.readthedocs.io/en/latest/
* https://github.com/timkpaine/pyEX

The API calls are serviced via the API token for the account, we have a public and a private one. 

**DO NOT INLCUDE THE PRIVATE TOKEN IN THE SOURCE OR IN ANY FILES THAT WILL BE PUBLICLY TRACKED FOR VERSION CONTROL**. 

For pyEX you can simply add the token as a new environment variable called **IEX_TOKEN** and pyEX will take care of the rest. We only have a limited number of calls, but an unlimited number of "sandbox" calls, so always make sure to use this setting when you arent in production.