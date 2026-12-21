# Serverless GenAI Document Q&A

Ask questions about your own documents, using Amazon Bedrock. Deployed with Terraform.

```mermaid
flowchart LR
  C[Client] -->|SigV4| A[API Gateway HTTP API] --> L[Lambda]
  C -->|presigned PUT| S[(S3)]
  L --> S
  L --> B[Bedrock: Nova 2 Lite]
  L --> D[(DynamoDB)]
```

## Design
- IAM (SigV4) auth on every route, with throttling
- Least-privilege Lambda role
- Private bucket; uploads expire after 7 days, answers after 30
- Supports pdf, txt, md, docx, csv, html up to 4.5 MB

## Deploy
Requires Terraform 1.6+, AWS credentials and Bedrock access in the Region.

```bash
terraform -chdir=terraform init
terraform -chdir=terraform apply
```

## Use
Needs curl with `--aws-sigv4` and jq. Export `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
(and `AWS_SESSION_TOKEN` for temporary credentials).

```bash
API=$(terraform -chdir=terraform output -raw api_url)
call() {
  curl -s --aws-sigv4 "aws:amz:us-east-1:execute-api" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    ${AWS_SESSION_TOKEN:+-H "x-amz-security-token: $AWS_SESSION_TOKEN"} \
    -H "content-type: application/json" "$API$1" -d "$2"
}

RES=$(call /documents '{"filename":"report.pdf"}')
curl -T report.pdf "$(echo "$RES" | jq -r .uploadUrl)"
call /ask "{\"key\":\"$(echo "$RES" | jq -r .key)\",\"question\":\"Summarise the key findings\"}"
```

## Destroy
```bash
terraform -chdir=terraform destroy
```

## Limits and next steps
- Global inference may process requests in any commercial AWS Region; do not upload sensitive data
- Add remote state and an OIDC deploy workflow
- Add async processing for long-running documents
