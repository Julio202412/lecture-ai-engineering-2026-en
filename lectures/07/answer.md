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
HTTP/2 401
2026-12-06T21:53:47.374000+00:00 2026/12/06/[$LATEST]f39f3c2977c44d67aa3b4d0a7e0970d6 Using model: us.amazon.nova-lite-v1:0
2026-12-06T21:53:51.604000+00:00 2026/12/06/[$LATEST]f39f3c2977c44d67aa3b4d0a7e0970d6 Bedrock response: {"output": {"message": {"content": [{"text": "Hello, Julio! It's great to meet you. If there's anything you'd like to discuss or any questions you have, feel free to let me know. Whether it's about a specific topic, advice, or just a friendly chat, I'm here to help!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 61, "totalTokens": 64, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T21:53:51.614000+00:00 2026/12/06/[$LATEST]f39f3c2977c44d67aa3b4d0a7e0970d6 REPORT RequestId: 05e6c88c-f345-43ae-8f37-bba8d32e0901 Duration: 5977.10 ms Billed Duration: 6335 ms Memory Size: 128 MB Max Memory Used: 92 MB Init Duration: 356.92 ms
```

- Observations and questions

## Homework

<!-- Proceed in order and submit what you complete. -->

- Progress: Basic complete; Implementation, Advanced 1 and Advanced 2 not started.
- Work performed: Verified the deployed CloudFront page and Cognito-based chat API, tested unauthenticated access, confirmed the Lambda used Nova Lite, reviewed CloudWatch usage and execution metrics, and mapped the deployed Terraform resources.
- Basic results: The public page returned HTTP 200 from CloudFront. An unauthenticated `POST /chat` returned HTTP 401, so API Gateway's Cognito authorizer rejected the request before Lambda ran. The configured Cognito user can authenticate and make chat requests; addresses outside `allowed_emails` are not provisioned, and the app has no self-service sign-up. Lambda logs confirm successful Bedrock chat calls. At the sampled call, the model returned `end_turn` with 3 input tokens, 61 output tokens and 64 total tokens. Lambda ran for 5,977.10 ms, used 92 MB of 128 MB, billed for 6,335 ms and initialized in 356.92 ms.
- Where AI was used and what was verified myself: AI helped organize and draft this submission. I independently verified the account, live CloudFront HTTP status, unauthenticated API status, Terraform resource/state addresses and filtered Lambda log values.
- Observations and questions: Conversation history adds input tokens on later turns. My monthly estimate is based on the first observed request and is only a Bedrock inference estimate; it does not include Lambda, API Gateway, CloudFront, S3 or CloudWatch charges.

### Basic

- Progress: Basic complete.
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
