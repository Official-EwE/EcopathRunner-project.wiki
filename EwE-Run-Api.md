# Install the EwE Run Api on EDITO
First, you have to create an EDITO Datalab account.

If you then log into https://datalab.dive.edito.eu/my-services you see your username:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/8b06e5fa-b52e-40d3-a363-fb420feee7f3" />

In this case, it's `rikkert`.

Then you can go to the Service catalogue and search for `Ewe-run-api` and click on `launch`.
<img width="600" alt="image" src="https://github.com/user-attachments/assets/c87bd23b-3cc3-49ce-91e9-af4f0a6b33c6" />
 
Then once again, click on `launch`:
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/804b29d4-3424-4e2c-ad22-b66749f4c2b8" />


After it's deployed, you see a message:

<img width="300" alt="image" src="https://github.com/user-attachments/assets/9fe49d16-e456-47b7-ba08-9b8bb447353d" />

Click on `Return`


# Logging
When the service is running, logs will be produced. And they will be visible after clicking on the "EwE-Run-Api" service name.
<img width="400" alt="image" src="https://github.com/user-attachments/assets/1e3e8336-3362-4863-9246-d6fa2bb08091" />


# Calling the EwE Run Api

To execute the EwE Run API you need a client programm to call the Web API.

You can use Postman for this.

## Check if the Web api can be reached using the healthz endpoint
Open Postman, create a `HTTP` request and enter the following address: https://user-<user>-ewe-run-api.lab.dive.edito.eu/healthz and press "Send".

(change <user> with your username)

The answer should be "healthy".

<img width="440" alt="image" src="https://github.com/user-attachments/assets/3fb4e445-48b9-4cc5-8ace-fa68dc6d4543" />


## Check the ewerun endpoint
Create a `http` request and change it from `GET` to `POST`.

Enter the following address: https://user-rikkert-ewe-run-api.lab.dive.edito.eu/ewerun?inputFolder=Testdata/AnchovyBay&outputFolder=Testoutput/AnchovyBay


In the `Body` tab, enter the following JSON message, and press "Send":

` {

    "Configuration": {
        "ModelFile": "AnchovyBay.eiixml",
        "EcosimScenario": 1,
        "EcosimTimeseries": 0,
        "EcospaceScenario": 1,
        "SaveWithHeader": true,
        "ExtDataConfigFile": "AnchovyBay_extdata.xml",
        "RunYears": 50
    },
    "EcospaceRun": {
        "RunSpinupYears": 10,
        "UseIBM": true,
        "SaveFirstYear": 2005,
        "SaveAnnual": true,
        "SaveContentAsc": [ "biomass", "catch", "effort" ],
        "SaveContentCsv": [ "xyz" ],
        "Changes": [
            {
                "Date": "start",
                "Modifications": {
                    "ecospace.mpa[1].map.fill": 0
                }
            },
            {
                "Date": "1-1-2025",
                "Modifications": {
                    "ecospace.mpa[1].map.load": "mpa_test.asc"
                }
            }
        ]
    }
}
`

The result should be OK. But at the moment it isn't, because the EwE Run API is not being worked on.
