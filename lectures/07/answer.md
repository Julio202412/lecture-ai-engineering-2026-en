# Lecture 07 answers

## Exercise

<!-- Leave unfinished steps blank. Omit account IDs, emails, tokens, passwords and public app URLs. The STS ARN includes your email. Copy plan excerpts using the redacted command from STEP 3 item 5. -->

Paste the filtered plan from STEP 3 item 5.

- STEP 3 final plan line
- STEP 3 block from `# aws_lambda_function.chat will be created` through the closing brace

```text
Plan: 0 to add, 1 to change, 0 to destroy.

# aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-06T21:22:06.701+0000" -> (known after apply)
      ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
        tags                           = {}
        # (30 unchanged attributes hidden)
        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

- STEP 4 final apply line
- STEP 4 `cloudfront_distribution_id`
- STEP 5 unauthenticated API result (first curl line)
- STEP 5 Lambda logs (filtered using the command in the exercise)

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
cloudfront_distribution_id = "<CLOUDFRONT_DISTRIBUTION_ID>"
HTTP/2 401

2026-12-08T15:31:27.755000+00:00 2026/12/08/[$LATEST]ad512cf8e04b4d9eb3733f1910b7bda5 Using model: us.amazon.nova-lite-v1:0
2026-12-08T15:31:31.809000+00:00 2026/12/08/[$LATEST]ad512cf8e04b4d9eb3733f1910b7bda5 Bedrock response: {"usage":{"inputTokens":7,"outputTokens":67,"totalTokens":74},"stopReason":"end_turn"}
2026-12-08T15:31:31.815000+00:00 2026/12/08/[$LATEST]ad512cf8e04b4d9eb3733f1910b7bda5 REPORT RequestId: 5ec5df04-cb9a-4878-8a45-5f6ddb6bb1a9 Duration: 6008.92 ms Billed Duration: 6366 ms Memory Size: 128 MB Max Memory Used: 92 MB
```

- Observations and questions

The app was already represented in Terraform state, so the saved plan changed the
Lambda in place rather than creating the 36 base resources. The unsigned POST
request was rejected by API Gateway before Lambda ran. The signed-in browser
question reached Lambda and returned Nova Lite output in 6.009 seconds.
The account has a zero-daily-token throttle for direct Bedrock testing, but the
app can use the configured shared-role fallback.

## Homework

<!-- Proceed in order and submit what you complete. -->

- Progress (Basic / Implementation / Advanced 1 / Advanced 2)
- Work performed
- Basic results (operation, access, architecture and monthly estimate)
- Where you used AI and what you verified yourself
- Observations and questions

- Progress: Basic complete; Implementation, Advanced 1, and Advanced 2 not started.
- Work performed: configured AWS SSO, created/reused the Terraform state bucket,
  rebuilt the React frontend, initialized Terraform, planned and applied the
  saved plan, tested the unauthenticated API, signed in, asked one question,
  and collected filtered Lambda logs.
- Basic results:
  - Operation time: the signed-in question returned at approximately 15:31 UTC
    on 2026-12-08. Lambda `Duration` was 6008.92 ms, with a 356.14 ms cold-start
    portion in the report.
  - Model: `us.amazon.nova-lite-v1:0`.
  - Usage: 7 input tokens, 67 output tokens, 74 total tokens.
  - Access: CloudFront is the public entry for the static page. Cognito sign-in
    is required before the frontend can call `/chat`; only allowlisted emails
    can receive accounts and sign up is disabled. API Gateway's Cognito
    authorizer rejects calls without a valid token. The unauthenticated check
    returned HTTP 401. The page itself can be loaded publicly, but chat/API use
    requires login.
  - Architecture: CloudFront (`aws_cloudfront_distribution.website`) serves S3
    website objects (`aws_s3_bucket.website` and uploaded assets).
    `aws_cognito_user_pool.chatbot`, its client, and the allowlisted Cognito user
    handle sign-in. API Gateway (`aws_api_gateway_rest_api.chatbot` and
    `/chat`) validates the Cognito token, invokes
    `aws_lambda_function.chat`, and Lambda uses the Nova Lite Bedrock model and
    writes to `aws_cloudwatch_log_group.chat_lambda`. The IAM role and inline
    Bedrock policy permit model invocation.
  - Monthly estimate for 100 users x 10 questions x 20 days = 20,000 calls:
    using the observed per-call usage and Amazon Nova Lite rates of
    USD 0.06 per 1M input tokens and USD 0.24 per 1M output tokens:
    20,000 x (7/1,000,000 x 0.06 + 67/1,000,000 x 0.24) = about USD 0.33/month
    for inference before discounts. Ongoing conversation history would increase
    input tokens. Lambda, API Gateway, CloudFront, S3, and CloudWatch Logs add
    separate charges; the final total depends on duration, response data,
    requests, transfer, retention, and AWS free-tier eligibility.
- Where I used AI: I used Copilot to organize the Terraform, AWS CLI, and report
  steps and to verify command outputs. I verified the AWS account target,
  Terraform plan/apply, HTTP 401, signed-in browser answer, model, token usage,
  Lambda duration, and Terraform resource state myself.
- Observations and questions: Direct Bedrock testing was throttled after the
  zero daily token allowance was reached. The app log came from a successful
  signed-in call. No implementation or Advanced work was attempted.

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
