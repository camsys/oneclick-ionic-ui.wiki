# Deploy Instructions
## For QA

1. Navigate to your local repo.

`cd oneclick-ionic-ui`

2. Configure AWS profile if not done previously. See [devops](https://github.com/camsys/oneclick-devops/tree/master/ieuw) for AWS credentials.

`aws configure --profile ieuw`

3. Build.

`ionic build`

4. Deploy to S3.

`aws s3 sync ./www/ s3://ui-ieuw-qa --acl public-read --profile ieuw`

5. Navigate to [site](http://ui-ieuw-qa.s3-us-west-1.amazonaws.com/index.html#/home) and smoke test.

## For Production

Repeat earlier steps for QA.

4. Deploy to S3.

`aws s3 sync ./www/ s3://www.211ride.org --acl public-read --profile ieuw`

5. Navigate to [site](http://www.211ride.org/#/home) and smoke test.