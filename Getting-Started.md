### Deploying to Heroku

Deploy the Heroku components of the app using the button below.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

### Deploying to Force.com

This project is built using [Salesforce DX](https://www.salesforce.com/products/platform/products/salesforce-dx/).

1. If you don't have the SFDX CLI...
	* Download it [here](https://developer.salesforce.com/tools/sfdxcli)
	* Or alternatively, install via brew:
		* `brew cask install sfdx`
1. Sign up for a Dev Hub trial
	1. Complete the form on the [sign up page](https://developer.salesforce.com/promotions/orgs/dx-signup)
	1. Note. The org will expire in 30 days
1. Open the command line and navigate to the root folder of this project
	* Authorize the Dev Hub:
		* `sfdx force:auth:web:login`
		* Enter username and password
		* Press allow when prompted to allow access to 'Global Connected App'
1. Create a scratch org:
	* `sfdx force:org:create -f src/apex/config/project-scratch-def.json -a orizuru-sample-app`
1. Push source to scratch org:
	* `sfdx force:source:push -u orizuru-sample-app`
1. Assign yourself the Primes permission set:
	1. `sfdx force:user:permset:assign -n OrizuruAdmin -u orizuru-sample-app`
1. Launch the scratch org in a browser:
	1. `sfdx force:org:open -u orizuru-sample-app`

### Update Named Credential

When communicating between Force.com and Heroku, we use a Named Credential. The URL of this credential needs to be updated for the sample app to work.

This can be done by following these steps:

1. Log in the the Salesforce organization into which you deployed the components.
1. Go to `Setup`.
1. Select `Security` > `Named Credentials`.
1. Select `Orizuru` and then `Edit`.
1. Update the URL to your Heroku app URL e.g. _https://my-app-123.herokuapp.com_
1. Select `Save`.

### Update Connected App

When communicating between Force.com and Heroku, we use a Connected App with a certificate to verify user identity.

A certificate can be generated using the following steps:

1. Run `openssl version` to check that you have OpenSSL installed
	* If you don't have OpenSSL then it can be installed via brew:

		* `brew install openssl`

1. Run the following OpenSSL command to generate your private key and public certificate. Answer the questions when prompted.
	
	`openssl req -newkey rsa:2048 -nodes -keyout key.pem -x509 -days 365 -out certificate.pem`

1. Review the created certificate:
	
	`openssl x509 -text -noout -in certificate.pem`

This will have generated two files:

* key.pem - the private key
* certificate.pem - the public key
	
The private key is used as the `JWT_SIGNING_KEY` environment variable on Heroku and the public key is used as the certificate of the Connected App.

The `Deploy to SFDX` button will have deployed a Connected App without a certificate. 

To update the app:
1. Log in the the Salesforce organization into which you deployed the components.
1. Go to `Setup`.
1. Select `Apps` > `App Manager`.
1. Select the dropdown for the `Orizuru` connected app and then `Edit`.
1. In the `API (Enable OAuth Settings)`section:
	* Select `Use digital signatures`
	* Select `Choose File` and select the `certificate.pem` file that you generated earlier.
1. Select `Save`.

The policies of the Connected app also need to be changed. This can be done by following these steps:
1. Go to `Setup`.
1. Select `Apps` > `Connected Apps` > `Manage Connected Apps`.
1. Select `Orizuru` then `Edit Policies`.
1. In the `OAuth policies` section, update the `Permitted Users` to `Admin approved users are pre-authorized`.
1. Select `Save`.


### Update Google Maps API Key
The application requires a google maps Embed API Key to display embedded maps on the Route object page. 

To retrieve an API key:
1. Go to `https://developers.google.com/maps/documentation/embed/get-api-key`
1. Select `GET A KEY`

Save this key for later. 

To update this:
1. Go to `Set up`.
1. Select `Custom code` > `Custom setting`.
1. Select `Manage` on `Orizuru Settings`.
1. Select `New` in the listview.
1. Select a profile and enter your Google maps API key.
1. Select `Save`

