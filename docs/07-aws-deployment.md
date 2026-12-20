# Deploy to AWS

Goal: run the Spring Boot backend and React frontend on AWS with CI/CD. Use the free tier and delete resources when you finish, to avoid charges.

## Learning path
- [ ] **Docker**: write a multi-stage `Dockerfile` for Spring Boot, use Docker Compose for local app + Postgres
- [x] **IAM**: users vs roles, least privilege, never use the root account _(done 2026-12-20)_
- [ ] **Networking**: VPC, public/private subnets, security groups, Internet Gateway, NAT
- [ ] **Compute**: EC2 (learn first), then **ECS Fargate** (recommended), and EKS for awareness
- [ ] **Database**: RDS PostgreSQL in a private subnet
- [ ] **Storage and frontend**: S3 static hosting + CloudFront for React
- [ ] **Traffic**: Application Load Balancer, Route 53, ACM certificates (HTTPS)
- [ ] **Config and secrets**: SSM Parameter Store, Secrets Manager
- [ ] **Registry**: ECR
- [ ] **Observability**: CloudWatch logs, metrics, alarms
- [ ] **Messaging**: SQS/SNS, MSK (Kafka) awareness
- [ ] **CI/CD**: GitHub Actions to build, test, push to ECR, deploy to ECS
- [ ] **IaC**: Terraform or CloudFormation basics

## Suggested deployment (step by step)
1. Containerise the backend and push the image to ECR.
2. Create a VPC with 2 public and 2 private subnets.
3. Create an RDS Postgres instance in the private subnets.
4. Create an ECS cluster (Fargate), a task definition (env vars from Secrets Manager), and a service behind an ALB.
5. Build the React app (`npm run build`), upload to S3, and serve through CloudFront.
6. Point a domain to CloudFront and the ALB with Route 53, and enable HTTPS.
7. Add a GitHub Actions workflow: test, build image, push to ECR, update the ECS service.
8. Add CloudWatch alarms for 5xx errors and CPU.

## Sample GitHub Actions workflow (outline)
```yaml
name: deploy
on:
  push:
    branches: [main]
jobs:
  build-deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write   # OIDC to AWS, no long-lived keys
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 21 }
      - run: ./mvnw -B verify
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ap-south-1
      - uses: aws-actions/amazon-ecr-login@v2
      # build, tag, push image, then register the new task definition and update the ECS service
```

## Common interview questions
1. EC2 vs ECS vs EKS vs Lambda: when do you use each?
2. How do you design a VPC for a 3-tier app?
3. Security group vs NACL.
4. How do you store secrets and database credentials?
5. How do you do zero-downtime deployments on ECS?
6. How do you scale the application (auto scaling policies)?
7. How do you monitor and troubleshoot a failing container?
8. How does CloudFront + S3 serve a React app, and how do you handle SPA routing and cache invalidation?
9. How do you secure RDS?
10. Explain your CI/CD pipeline end to end.
11. How do you keep AWS costs under control?
