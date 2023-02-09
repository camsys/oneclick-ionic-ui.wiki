# Deploy Instructions
## For QA or DEV

Instructions correspond to deploy/CLIENTNAME/CLIENTNAME-ENV.sh script.

1. **Navigate to your local repo**.

`cd oneclick-ionic-ui`

2. **Configure AWS profile** if not done previously. See [devops](https://github.com/camsys/oneclick-devops/tree/master/CLIENTNAME) for AWS credentials.

`aws configure --profile ieuw`

3. Update git branches if necessary and check out correct branch

   If this is the first deployment of a new version, perform these steps: 
     * Update version number found in the `deploy/version.ts` file
     * Create a new branch from `develop` called `release/X.X.X` and check it out
     * Commit the changes to `deploy\version.ts` to the new release branch 

   If this is not the first deployment of a new version, perform these steps:
     * Switch to the `release/X.X.X` branch you are deploying

4. **Upload any translation key migration json files** to the target OCC server.  These files are found in `deploy/i18n-migrations`.  All files since the last deployment to your target should be uploaded.  They are uploaded on the admin console translations page.  Use the JSON import feature for 'EN' at the bottom of the page.  Once the new keys are imported, run the auto-translate function on the page for each of the new keys.  Check the migration file to get the name in order to find it easily.

5. **Update localization json files** from target OCC server database. Languages are client-specific. A script that runs this update can be found at `deploy/CLIENTNAME/assets/i118n/_locale-CLIENTNAME-ENV.sh`.  Use the script for the environment to which you are deploying.

Here are some examples of the lines in that script for reference:
```
cd src/assets/i18n/
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=en&format=json" -o en.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=es&format=json" -o es.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=pt&format=json" -o pt.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=vi&format=json" -o vi.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=ht&format=json" -o ht.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=zh&format=json" -o zh.json
curl "http://occ-ieuw-qa.herokuapp.com/api/v1/translations/all?lang=fa&format=json" -o fa.json
cd ../../..
```

6. Navigate to the client's deploy folder at `deploy/CLIENTNAME` and then **run the qa or dev deploy** script:

`./CLIENTNAME-ENV.sh`

This script will **automatically** deploy to S3 as described here:

DO NOT RUN (included in script) `aws s3 sync ../../www/ s3://ui-ieuw-qa --acl public-read --profile ieuw`

7. Navigate to qa or dev site (for 211Ride, [site](http://ui-ieuw-qa.s3-us-west-1.amazonaws.com/index.html#/home)) and smoke test.

* Plan a trip.
* Check that back-end API calls are being made in Network tab.

## For Production

Instructions correspond to deploy/CLIENTNAME/CLIENTNAME-prod.sh script.

1. **Configure AWS profile** if not done previously. See [devops](https://github.com/camsys/oneclick-devops/tree/master/CLIENTNAME) for AWS credentials.

`aws configure --profile ieuw`

2. **Navigate to your local repo**.

`cd oneclick-ionic-ui`

3. Switch to the `release/X.X.X` branch you are deploying.

4. Upload any translation key migration json files to the target OCC server.  These files are found in `deploy/i18n-migrations`.  All files since the last deployment to your target should be uploaded.  They are uploaded on the admin console translations page.  Use the JSON import feature for 'EN' at the bottom of the page.  Once the new keys are imported, run the auto-translate function on the page for each of the new keys.  Check the migration file to get the name in order to find it easily.

5. **Update localization json files** from Production database. Languages are client-specific. A script that runs this update can be found at `deploy/CLIENTNAME/assets/i118n/_locale-CLIENTNAME-prod.sh`.

6. Navigate to the client's deploy folder (for example `deploy/211ride`) and then **run the prod deploy** script:

`./211ride-prod.sh`

This script will **automatically** deploy to S3 as described here:

DO NOT RUN (included in script) `aws s3 sync ../../www/ s3://www.211ride.org --acl public-read --profile ieuw`

7. Navigate to production site (for 211Ride, [site](http://www.211ride.org/#/home)) and smoke test.