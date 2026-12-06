# Lecture 07 answers

## Exercise

<!-- Leave unfinished steps blank. Omit account IDs, emails, tokens, passwords and public app URLs. The STS ARN includes your email. Copy plan excerpts using the redacted command from STEP 3 item 5. -->

Paste the filtered plan from STEP 3 item 5.

- STEP 3 final plan line
- STEP 3 block from `# aws_lambda_function.chat will be created` through the closing brace

```text

```

- STEP 4 final apply line
- STEP 4 `cloudfront_distribution_id`
- STEP 5 unauthenticated API result (first curl line)
- STEP 5 Lambda logs (filtered using the command in the exercise)

```text

```

- Observations and questions

## Homework

<!-- Proceed in order and submit what you complete. -->

- Progress: Basic complete (not yet committed/pushed); later levels not started.
- Work performed: Deployed the baseline app, tested sign-in and a chat response, checked the unauthenticated API response, reviewed Lambda metrics, and verified resource addresses.
- AI use and verification: AI helped draft this section and checked that the public landing page loads and displays a sign-in form. I signed in, tested a chat response, and reviewed the CloudWatch metrics.
- Observations and questions: Conversation history increases input-token usage. The inference estimate excludes additional AWS service charges and is based on one observed request.

### Basic

- Progress: Basic results documented; resource addresses verified with `terraform state list`. Submit the file.
- Log timestamps: `2026-12-06T21:53:51.604000+00:00` (`Bedrock response`) and `2026-12-06T21:53:51.614000+00:00` (`REPORT`)
- Model: `us.amazon.nova-lite-v1:0`
- Bedrock usage for one successful request: 3 input tokens, 61 output tokens (64 total); no cache read/write tokens. Stop reason: `end_turn`.
- Lambda execution time: 5,977.10 ms; cold-start initialization: 356.92 ms; billed duration: 6,335 ms; peak memory: 92 MB of 128 MB.
- Access:
  - The static page is publicly reachable through CloudFront; signing in is required to send chat requests.
  - Only the email addresses configured in `allowed_emails` are provisioned in Cognito. Self-service sign-up is disabled.
  - `POST /chat` requires a valid Cognito token. The unauthenticated curl test returned HTTP 401; API Gateway rejects it before Lambda runs.
- Architecture resources verified with `terraform state list`:

| Role | Terraform resource addresses |
|---|---|
| CDN | `aws_cloudfront_distribution.website`, `aws_cloudfront_origin_access_control.website` |
| Static files | `aws_s3_bucket.website`, `aws_s3_bucket_policy.website`, `aws_s3_bucket_public_access_block.website`, `aws_s3_bucket_cors_configuration.website`, `aws_s3_object.frontend[...]`, `aws_s3_object.index_html`, `aws_s3_object.config_js` |
| Sign-in | `aws_cognito_user_pool.chatbot`, `aws_cognito_user_pool_client.chatbot`, `aws_cognito_user.allowed[...]` |
| API entry | `aws_api_gateway_rest_api.chatbot`, `aws_api_gateway_resource.chat`, `aws_api_gateway_authorizer.cognito`, `aws_api_gateway_method.chat_post`, `aws_api_gateway_integration.chat_post`, `aws_api_gateway_method.options[...]`, `aws_api_gateway_integration.options[...]`, `aws_api_gateway_method_response.options[...]`, `aws_api_gateway_integration_response.options[...]`, `aws_api_gateway_gateway_response.cors[...]`, `aws_api_gateway_deployment.chatbot`, `aws_api_gateway_stage.prod` |
| Request handling | `aws_lambda_function.chat`; `aws_lambda_permission.api_gateway` lets API Gateway invoke it |
| Answers | Bedrock is called by the Lambda using the configured model ID; `aws_iam_role_policy.chat_lambda_bedrock` grants model invocation and, when configured, permission to assume the temporary shared role. Bedrock itself is not a Terraform-managed resource here. |
| Logs | `aws_cloudwatch_log_group.chat_lambda` |

The separately created Terraform state bucket is the backend and is not part of the app resources managed in this state.

- Monthly inference estimate (before free-tier discounts; excludes Lambda, API Gateway, CloudFront, S3, and CloudWatch charges):
  - Assumption: 100 users × 10 questions/day × 20 days = 20,000 calls/month.
  - Rates for `us.amazon.nova-lite-v1:0` in `us-east-1`, checked at [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/): $0.06 per 1M input tokens and $0.24 per 1M output tokens.
  - Flat-usage estimate using the observed 3 input and 61 output tokens per call: 20,000 × (3 × $0.06 + 61 × $0.24) ÷ 1,000,000 = **$0.2964/month** (about $0.30).
  - With ten turns of conversation history, estimated average input rises to about 291 tokens/call (3, 67, 131, …, 579). That gives 5.82M input tokens and 1.22M output tokens: (5.82 × $0.06) + (1.22 × $0.24) = **$0.642/month** (about $0.64).
  - These estimates assume the observed output usage is representative. Conversation history increases input tokens; Lambda, API Gateway, CloudFront, S3, and CloudWatch Logs add charges. Check free-tier eligibility separately.

### Implementation

- Change and reason
- Plan differences (final line and changed resources)
- Before/after results for the same question
- Rollback procedure and result

### Advanced 1

- Provider and model
- API details (authentication and request/response format)
- How the API key was provided (omit the key)
- Observed failure and evidence for its cause and fix
- Results (for example Lambda logs)
- Restoration before Advanced 2 (final plan line and `Using model:`)

### Advanced 2

<!-- Redact IDs and emails. Use the redacted STEP 3 command for plan excerpts. -->

- 2-1 criteria set before Green
- 2-1 Green change
- 2-1 final plan lines for alias, canary, switch and rollback
- 2-1 canary counts by version and observed differences
- 2-1 switch or rollback decision and reason
- 2-1 rollback time
- 2-1 drift after changing the alias outside Terraform and how you reconciled it
- 2-2 AI used and prompt
- 2-2 deployment report and decision
- 2-2 canary report and decision
- 2-2 switch report and decision
- 2-2 AI mistakes or rule violations and differences from 2-1

## Cleanup

<!-- Complete and push when done with AWS. If continuing beyond the deadline, record the planned cleanup date and update this section afterward. -->

- Cleanup status (done / scheduled, with date)
- Final `terraform destroy` line
- Final state bucket deletion line (redact the account ID)
