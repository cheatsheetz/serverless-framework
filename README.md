# Serverless Framework Cheat Sheet

A toolkit for building and deploying serverless applications across AWS Lambda, Azure Functions, Google Cloud Functions, and more. This cheat sheet covers deployment strategies, monitoring, and best practices for production serverless applications.

---

## Table of Contents
- [Installation & Setup](#installation--setup)
- [Basic Commands](#basic-commands)
- [Configuration](#configuration)
- [Function Development](#function-development)
- [Deployment Strategies](#deployment-strategies)
- [Event-Driven Architecture](#event-driven-architecture)
- [Performance Optimization](#performance-optimization)
- [Cost Optimization](#cost-optimization)
- [Monitoring & Debugging](#monitoring--debugging)
- [Security Best Practices](#security-best-practices)
- [Production Patterns](#production-patterns)

---

## Installation & Setup

| Command | Description | Example |
|---------|-------------|---------|
| `npm install -g serverless` | Install Serverless Framework globally | `npm install -g serverless` |
| `serverless create --template` | Create new project from template | `sls create --template aws-nodejs --path my-service` |
| `sls config credentials --provider aws --key KEY --secret SECRET` | Configure AWS credentials | `sls config credentials --provider aws --key AKIA... --secret abc123` |
| `sls plugin install` | Install plugins | `sls plugin install --name serverless-webpack` |

## Basic Commands

| Command | Description | Example |
|---------|-------------|---------|
| `sls deploy` | Deploy entire service | `sls deploy --stage prod --region us-east-1` |
| `sls deploy function` | Deploy single function | `sls deploy function --function hello` |
| `sls invoke` | Invoke function remotely | `sls invoke --function hello --data '{"key":"value"}'` |
| `sls invoke local` | Invoke function locally | `sls invoke local --function hello --data file://event.json` |
| `sls logs` | View function logs | `sls logs --function hello --tail` |
| `sls remove` | Remove deployed service | `sls remove --stage dev` |
| `sls info` | Display service information | `sls info --stage prod` |

## Configuration

### serverless.yml Structure
```yaml
service: my-service

provider:
  name: aws
  runtime: nodejs18.x
  region: us-east-1
  stage: ${opt:stage, 'dev'}
  environment:
    STAGE: ${self:provider.stage}
  iam:
    role:
      statements:
        - Effect: Allow
          Action:
            - dynamodb:Query
            - dynamodb:Scan
          Resource: !GetAtt UsersTable.Arn

functions:
  hello:
    handler: handler.hello
    events:
      - http:
          path: /hello
          method: get
          cors: true
    environment:
      TABLE_NAME: ${self:custom.tableName}

resources:
  Resources:
    UsersTable:
      Type: AWS::DynamoDB::Table
      Properties:
        TableName: ${self:custom.tableName}
        BillingMode: PAY_PER_REQUEST
        AttributeDefinitions:
          - AttributeName: id
            AttributeType: S
        KeySchema:
          - AttributeName: id
            KeyType: HASH

custom:
  tableName: ${self:provider.stage}-users
  webpack:
    webpackConfig: webpack.config.js
    includeModules: true

plugins:
  - serverless-webpack
  - serverless-offline
```

### Multi-Provider Configuration
```yaml
# AWS
provider:
  name: aws
  runtime: nodejs18.x
  region: us-east-1

# Azure
provider:
  name: azure
  runtime: nodejs18
  region: West US 2

# Google Cloud
provider:
  name: google
  runtime: nodejs18
  region: us-central1
  project: my-project-id
```

## Function Development

### Handler Patterns
```javascript
// AWS Lambda Handler
exports.hello = async (event, context) => {
  try {
    const body = JSON.parse(event.body);
    
    return {
      statusCode: 200,
      headers: {
        'Content-Type': 'application/json',
        'Access-Control-Allow-Origin': '*'
      },
      body: JSON.stringify({
        message: 'Hello World',
        input: body
      })
    };
  } catch (error) {
    return {
      statusCode: 500,
      body: JSON.stringify({ error: error.message })
    };
  }
};

// Async/Await Pattern
exports.asyncHandler = async (event) => {
  const result = await someAsyncOperation();
  return {
    statusCode: 200,
    body: JSON.stringify(result)
  };
};

// Error Handling
exports.errorHandler = async (event) => {
  try {
    const result = await riskyOperation();
    return successResponse(result);
  } catch (error) {
    console.error('Error:', error);
    return errorResponse(error.message);
  }
};
```

### Environment Variables
```yaml
# Global environment variables
provider:
  environment:
    STAGE: ${self:provider.stage}
    LOG_LEVEL: info

# Function-specific variables
functions:
  hello:
    environment:
      TABLE_NAME: ${self:custom.tableName}
      API_KEY: ${env:API_KEY}
```

## Deployment Strategies

### Stage-based Deployments
```yaml
# serverless.yml
provider:
  stage: ${opt:stage, 'dev'}
  
custom:
  stages:
    dev:
      memory: 128
      timeout: 30
    prod:
      memory: 512
      timeout: 60

functions:
  hello:
    handler: handler.hello
    memorySize: ${self:custom.stages.${self:provider.stage}.memory}
    timeout: ${self:custom.stages.${self:provider.stage}.timeout}
```

### Blue-Green Deployments
```yaml
plugins:
  - serverless-plugin-canary-deployments

functions:
  hello:
    handler: handler.hello
    deploymentSettings:
      type: Linear10PercentEvery1Minute
      alias: Live
```

### CI/CD Pipeline
```yaml
# .github/workflows/deploy.yml
name: Deploy Serverless
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run test
      - run: sls deploy --stage prod
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

## Event-Driven Architecture

### HTTP Events
```yaml
functions:
  api:
    handler: handler.api
    events:
      - http:
          path: /{proxy+}
          method: ANY
          cors: true
      - http:
          path: /users/{id}
          method: get
          request:
            parameters:
              paths:
                id: true
```

### Scheduled Events
```yaml
functions:
  cronJob:
    handler: handler.cron
    events:
      - schedule: rate(1 hour)
      - schedule: cron(0 8 * * ? *)
```

### Stream Events
```yaml
functions:
  processStream:
    handler: handler.stream
    events:
      - stream:
          type: dynamodb
          arn:
            Fn::GetAtt: [UsersTable, StreamArn]
          batchSize: 10
          startingPosition: LATEST
```

### SNS/SQS Events
```yaml
functions:
  processQueue:
    handler: handler.queue
    events:
      - sqs:
          arn: arn:aws:sqs:region:account:myQueue
          batchSize: 10
      - sns:
          topicName: myTopic
          displayName: My Topic
```

## Performance Optimization

### Memory and Timeout Configuration
```yaml
functions:
  heavyTask:
    handler: handler.heavy
    memorySize: 1024  # MB
    timeout: 60       # seconds
    reservedConcurrency: 10
```

### Connection Reuse
```javascript
// Outside handler for connection reuse
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
  // Handler code using reused connection
  const result = await dynamodb.get({
    TableName: 'users',
    Key: { id: event.pathParameters.id }
  }).promise();
  
  return {
    statusCode: 200,
    body: JSON.stringify(result.Item)
  };
};
```

### Cold Start Optimization
```yaml
plugins:
  - serverless-webpack
  - serverless-plugin-warmup

custom:
  webpack:
    webpackConfig: webpack.config.js
    includeModules:
      forceExclude:
        - aws-sdk
  warmup:
    enabled: true
    events:
      - schedule: rate(5 minutes)
```

## Cost Optimization

### Reserved Concurrency
```yaml
functions:
  criticalFunction:
    handler: handler.critical
    reservedConcurrency: 50  # Reserve capacity
  
  nonCriticalFunction:
    handler: handler.nonCritical
    reservedConcurrency: 0   # Prevent cold starts
```

### Right-sizing Functions
```yaml
# Cost-optimized configuration
functions:
  lightFunction:
    memorySize: 128    # Minimum for cost efficiency
    timeout: 3         # Keep timeouts short
  
  cpuIntensiveFunction:
    memorySize: 3008   # More CPU power
    timeout: 15        # Longer timeout for processing
```

## Monitoring & Debugging

### CloudWatch Integration
```yaml
functions:
  monitored:
    handler: handler.monitored
    events:
      - cloudwatchLog:
          logGroup: '/aws/lambda/my-function'
          filter: '[timestamp, request_id, level="ERROR"]'
```

### Custom Metrics
```javascript
const AWS = require('aws-sdk');
const cloudwatch = new AWS.CloudWatch();

exports.handler = async (event) => {
  try {
    // Your function logic
    const result = await processData(event);
    
    // Custom metric
    await cloudwatch.putMetricData({
      Namespace: 'MyApp',
      MetricData: [{
        MetricName: 'ProcessedItems',
        Value: result.count,
        Unit: 'Count'
      }]
    }).promise();
    
    return success(result);
  } catch (error) {
    // Error metric
    await cloudwatch.putMetricData({
      Namespace: 'MyApp',
      MetricData: [{
        MetricName: 'Errors',
        Value: 1,
        Unit: 'Count'
      }]
    }).promise();
    
    throw error;
  }
};
```

### Distributed Tracing
```yaml
provider:
  tracing:
    lambda: true
    apiGateway: true

functions:
  traced:
    handler: handler.traced
    tracing: Active
```

## Security Best Practices

### IAM Role Configuration
```yaml
provider:
  iam:
    role:
      statements:
        - Effect: Allow
          Action:
            - dynamodb:GetItem
            - dynamodb:PutItem
          Resource: 
            - !GetAtt UsersTable.Arn
        - Effect: Deny
          Action:
            - dynamodb:DeleteItem
          Resource: "*"
```

### Environment Variable Encryption
```yaml
provider:
  environment:
    ENCRYPTED_VAR: ${ssm:/myapp/prod/secret~true}
    
functions:
  secure:
    handler: handler.secure
    kmsKeyArn: arn:aws:kms:region:account:key/key-id
```

### VPC Configuration
```yaml
provider:
  vpc:
    securityGroupIds:
      - sg-12345678
    subnetIds:
      - subnet-12345678
      - subnet-87654321
```

## Production Patterns

### Error Handling Pattern
```javascript
const createResponse = (statusCode, body) => ({
  statusCode,
  headers: {
    'Content-Type': 'application/json',
    'Access-Control-Allow-Origin': '*'
  },
  body: JSON.stringify(body)
});

const errorHandler = (error) => {
  console.error('Error:', error);
  
  if (error.name === 'ValidationError') {
    return createResponse(400, { error: 'Invalid input' });
  }
  
  if (error.name === 'NotFoundError') {
    return createResponse(404, { error: 'Resource not found' });
  }
  
  return createResponse(500, { error: 'Internal server error' });
};

exports.handler = async (event) => {
  try {
    const result = await businessLogic(event);
    return createResponse(200, result);
  } catch (error) {
    return errorHandler(error);
  }
};
```

### API Gateway Integration
```yaml
functions:
  api:
    handler: handler.api
    events:
      - http:
          path: /{proxy+}
          method: ANY
          request:
            parameters:
              headers:
                Authorization: true
          integration: lambda-proxy
          response:
            headers:
              Access-Control-Allow-Origin: "'*'"
```

### Database Connection Pattern
```javascript
// Connection pooling for RDS
const mysql = require('mysql2/promise');

let connection;

const getConnection = async () => {
  if (!connection) {
    connection = await mysql.createConnection({
      host: process.env.DB_HOST,
      user: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
      database: process.env.DB_NAME
    });
  }
  return connection;
};

exports.handler = async (event) => {
  const conn = await getConnection();
  const [rows] = await conn.execute('SELECT * FROM users WHERE id = ?', [event.pathParameters.id]);
  
  return {
    statusCode: 200,
    body: JSON.stringify(rows[0])
  };
};
```

---

## Resources
- [Serverless Framework Documentation](https://www.serverless.com/framework/docs/)
- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/)
- [Serverless Stack](https://serverless-stack.com/)
- [Serverless Patterns](https://serverlesspatterns.com/)

---
*Originally compiled from various sources. Contributions welcome!*