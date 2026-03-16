# ConducoAI Development Agent Service - Documentation

The ConducoAI Development Agent Service is a specialized microservice that handles development-related tasks using LangChain's powerful framework. It provides capabilities for code generation, debugging, testing, deployment, and other development workflows.

## 🚀 Quick Start

### 1. Running the Dev Agent Service

```bash
# Option 1: Run directly
cd services/agents/dev-agent
python main.py

# Option 2: Run with Docker Compose (microservices)
docker-compose -f docker-compose.microservices.yml up dev-agent

# Option 3: Run all microservices
docker-compose -f docker-compose.microservices.yml up
```

### 2. REST API Usage

Once the service is running on `localhost:8100`, you can interact with it:

```bash
# Process a development task
curl -X POST "http://localhost:8100/process" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Fix authentication bug",
    "description": "Users cannot login with OAuth2, debug the issue",
    "external_source": "jira",
    "external_id": "PROJ-123"
  }'

# Get agent capabilities
curl -X GET "http://localhost:8100/capabilities"

# Check service health
curl -X GET "http://localhost:8100/health"

# Get service status
curl -X GET "http://localhost:8100/status"
```

### 3. Direct Python Usage

```python
import asyncio
from langchain_dev_agent import LangChainDevAgentService
from services.shared.base_service import TaskRequest

async def process_dev_task():
    # Create dev agent service
    dev_agent = LangChainDevAgentService()
    
    # Create task request
    task = TaskRequest(
        title="Implement user authentication",
        description="Add OAuth2 authentication with Google and GitHub providers",
        external_id="PROJ-123",
        external_source="jira"
    )
    
    # Process the task
    result = await dev_agent.process_task(task)
    
    if result.success:
        print(f"✅ Task completed: {result.result['summary']}")
        print(f"🔧 Code generated: {len(result.result.get('code_blocks', []))} blocks")
        print(f"🐛 Issues found: {len(result.result.get('issues_found', []))}")
    else:
        print(f"❌ Task failed: {result.error}")

asyncio.run(process_dev_task())
```

## 🎯 Capabilities

### Core Development Capabilities

The dev agent specializes in the following development tasks:

#### Code Generation
- **Feature Implementation**: Generate complete features based on requirements
- **API Development**: Create REST APIs, GraphQL endpoints, and microservices
- **Database Schemas**: Design and implement database models and migrations
- **Frontend Components**: Generate React, Vue, or Angular components
- **Configuration Files**: Create Docker, Kubernetes, and CI/CD configurations

#### Debugging & Troubleshooting
- **Bug Analysis**: Identify root causes of bugs and issues
- **Error Resolution**: Fix syntax errors, runtime errors, and logic bugs
- **Performance Issues**: Identify and resolve performance bottlenecks
- **Integration Issues**: Fix API integration and dependency problems
- **Environment Issues**: Resolve deployment and configuration problems

#### Testing & Quality Assurance
- **Unit Tests**: Generate comprehensive unit tests using pytest, Jest, etc.
- **Integration Tests**: Create integration tests for APIs and databases
- **Test Coverage**: Analyse and improve test coverage
- **Test Data**: Generate realistic test data and fixtures
- **Performance Tests**: Create load and stress tests

#### Deployment & Operations
- **Docker Configuration**: Create Dockerfiles and docker-compose files
- **Kubernetes**: Generate Kubernetes manifests and Helm charts
- **CI/CD Pipelines**: Create GitHub Actions, GitLab CI, and Jenkins pipelines
- **Infrastructure as Code**: Generate Terraform and CloudFormation templates
- **Monitoring**: Set up logging, metrics, and alerting

### Supported Technologies

#### Programming Languages
- **Python**: Django, Flask, FastAPI, pandas, NumPy
- **JavaScript**: Node.js, Express, React, Vue, Angular
- **Java**: Spring Boot, Maven, Gradle
- **Go**: Gin, Echo, standard library
- **TypeScript**: NestJS, Next.js, tRPC
- **Ruby**: Rails, Sinatra
- **PHP**: Laravel, Symfony
- **C#**: .NET Core, ASP.NET

#### Databases
- **SQL**: PostgreSQL, MySQL, SQL Server, SQLite
- **NoSQL**: MongoDB, Redis, Cassandra, DynamoDB
- **Search**: Elasticsearch, OpenSearch
- **Graph**: Neo4j, ArangoDB

#### Cloud Platforms
- **AWS**: EC2, S3, Lambda, RDS, DynamoDB
- **Google Cloud**: Compute Engine, Cloud Storage, Cloud Run
- **Azure**: Virtual Machines, Blob Storage, Functions
- **Cloud Providers**: DigitalOcean, Heroku, Vercel

## 🔧 LangChain Integration

### LangChain Components Used

```python
from langchain_openai import ChatOpenAI
from langchain.agents import create_agent
from langchain.tools import tool
from langchain_core.messages import HumanMessage, SystemMessage
from langchain_core.prompts import ChatPromptTemplate
```

### Development Tools

The dev agent provides specialized LangChain tools:

```python
@tool
def generate_code(requirements: str, language: str) -> str:
    """Generate code based on requirements and programming language"""
    return self._generate_code_tool(requirements, language)

@tool
def debug_code(code: str, error_message: str) -> str:
    """Debug code issues and provide fixes"""
    return self._debug_code_tool(code, error_message)

@tool
def write_tests(code: str, test_type: str) -> str:
    """Generate unit tests, integration tests, or end-to-end tests"""
    return self._write_tests_tool(code, test_type)

@tool
def optimize_performance(code: str, performance_type: str) -> str:
    """Optimize code for performance, memory, or scalability"""
    return self._optimize_performance_tool(code, performance_type)

@tool
def deploy_application(config: dict, platform: str) -> str:
    """Generate deployment configurations for various platforms"""
    return self._deploy_application_tool(config, platform)
```

### System Prompts

The dev agent uses specialized system prompts for different development tasks:

```python
SYSTEM_PROMPTS = {
    "code_generation": """
    You are an expert software developer specializing in {language}.
    Generate clean, maintainable, and well-documented code following best practices.
    Include error handling, logging, and test cases where appropriate.
    """,
    
    "debugging": """
    You are an expert debugging specialist.
    Analyse the provided code and error to identify the root cause.
    Provide clear explanations and step-by-step solutions.
    """,
    
    "testing": """
    You are a QA engineer specializing in automated testing.
    Generate comprehensive tests that cover edge cases and error scenarios.
    Use appropriate testing frameworks and patterns.
    """,
    
    "deployment": """
    You are a DevOps engineer specializing in deployment automation.
    Generate secure, scalable, and maintainable deployment configurations.
    Follow infrastructure as code and DevOps best practices.
    """
}
```

## 📊 Task Processing

### Request Analysis

The dev agent analyzes incoming requests to determine:

```python
analysis = await dev_agent._analyze_dev_request(task)
print(f"Task Type: {analysis['task_type']}")
print(f"Complexity: {analysis['complexity']}")
print(f"Technologies: {analysis['technologies']}")
print(f"Estimated Effort: {analysis['estimated_hours']} hours")
```

### Task Types Supported

- **Feature Development**: New features and functionality
- **Bug Fixes**: Debugging and issue resolution
- **Code Review**: Code analysis and improvement suggestions
- **Refactoring**: Code optimization and restructuring
- **Testing**: Test generation and quality assurance
- **Documentation**: API docs, README files, and code comments
- **Deployment**: Infrastructure and deployment automation

### Complexity Assessment

```python
complexity_levels = {
    "simple": {
        "description": "Small changes, bug fixes, simple scripts",
        "estimated_hours": 1-4,
        "examples": ["Fix typo", "Add validation", "Simple function"]
    },
    "medium": {
        "description": "Feature implementation, API endpoints, moderate refactoring",
        "estimated_hours": 4-16,
        "examples": ["Add user authentication", "Create REST API", "Database schema changes"]
    },
    "complex": {
        "description": "Large features, system redesign, performance optimization",
        "estimated_hours": 16-64,
        "examples": ["Microservice architecture", "Performance optimization", "Security overhaul"]
    }
}
```

## 🎛️ API Endpoints

| Endpoint | Method | Description |
|---------|--------|-------------|
| `/process` | POST | Process a development task |
| `/capabilities` | GET | Get agent capabilities and supported technologies |
| `/status` | GET | Check service status and health |
| `/health` | GET | Service health check |
| `/analyse` | POST | Analyse code without processing |

### Request Format

```json
{
  "title": "Implement user authentication",
  "description": "Add OAuth2 authentication with Google and GitHub providers",
  "external_id": "PROJ-123",
  "external_source": "jira",
  "config": {
    "language": "python",
    "framework": "fastapi",
    "database": "postgresql",
    "priority": "high"
  }
}
```

### Response Format

```json
{
  "success": true,
  "result": {
    "summary": "Implemented OAuth2 authentication with Google and GitHub",
    "code_blocks": [
      {
        "language": "python",
        "filename": "auth.py",
        "code": "import oauth2...",
        "description": "OAuth2 authentication implementation"
      }
    ],
    "files_created": ["auth.py", "models.py", "config.py"],
    "tests_generated": ["test_auth.py"],
    "documentation": ["API documentation updated"],
    "next_steps": ["Configure OAuth2 apps", "Update environment variables"],
    "estimated_effort": "8 hours",
    "complexity": "medium"
  },
  "metadata": {
    "task_type": "feature_development",
    "technologies": ["python", "fastapi", "oauth2"],
    "langchain_model_used": "claude-3-sonnet",
    "processing_time": "2.3s"
  }
}
```

## 🔗 Integrations

### Development Tools

#### Git Integration
```python
# Git operations
git_status = await dev_agent.git_integration.get_status()
create_branch = await dev_agent.git_integration.create_branch("feature/auth")
commit_changes = await dev_agent.git_integration.commit("Add OAuth2 authentication")
```

#### Jira Integration
```python
# Jira operations
jira_issue = await dev_agent.jira_integration.get_issue("PROJ-123")
update_status = await dev_agent.jira_integration.update_status("In Progress")
add_comment = await dev_agent.jira_integration.add_comment("Implementation started")
```

#### GitHub Integration
```python
# GitHub operations
create_pr = await dev_agent.github_integration.create_pull_request(
    title="Add OAuth2 authentication",
    description="Implements OAuth2 with Google and GitHub"
)
```

### External Services

#### Code Quality
- **SonarQube**: Code quality analysis
- **ESLint**: JavaScript linting
- **Pylint**: Python code analysis
- **Black**: Python code formatting

#### Testing Services
- **GitHub Actions**: CI/CD pipelines
- **Jest**: JavaScript testing
- **Pytest**: Python testing
- **Selenium**: End-to-end testing

#### Monitoring
- **Sentry**: Error tracking
- **DataDog**: Application monitoring
- **Grafana**: Metrics and dashboards

## 🚀 Deployment

### Environment Configuration

```bash
# Required environment variables
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key
PYTHONPATH=/app

# Development integrations
GITHUB_TOKEN=your_github_token
JIRA_URL=https://your-domain.atlassian.net
JIRA_USERNAME=your-email@company.com
JIRA_API_TOKEN=your-api-token

# Optional services
SONARQUBE_URL=http://sonarqube:9000
SENTRY_DSN=your_sentry_dsn
```

### Docker Deployment

```dockerfile
# services/agents/dev-agent/Dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
EXPOSE 8100

CMD ["python", "main.py"]
```

### Scaling Considerations

```yaml
# docker-compose.microservices.yml
dev-agent:
  build:
    context: .
    dockerfile: services/agents/dev-agent/Dockerfile
  ports:
    - "8100:8100"
  environment:
    - OPENAI_API_KEY=${OPENAI_API_KEY}
    - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
  deploy:
    replicas: 2
    resources:
      limits:
        memory: 1G
        cpus: '0.5'
```

## 🐛 Troubleshooting

### Common Issues

1. **"Failed to initialize LangChain agent"**
   - Solution: Check API keys and LangChain dependencies
   - Verify `OPENAI_API_KEY` and `ANTHROPIC_API_KEY` are set

2. **"Code generation failed"**
   - Solution: Check request format and required parameters
   - Ensure language and framework are supported

3. **"Git integration not working"**
   - Solution: Verify Git credentials and repository access
   - Check `GITHUB_TOKEN` permissions

4. **"High memory usage"**
   - Solution: Monitor task complexity and implement caching
   - Consider scaling horizontally with multiple instances

### Debug Mode

```python
# Enable detailed logging
import logging
logging.basicConfig(level=logging.DEBUG)

# Check LangChain decisions
analysis = await dev_agent._analyze_dev_request(task)
print(f"Full analysis: {analysis}")
```

### Performance Optimization

```python
# Configure model selection based on task complexity
if analysis["complexity"] == "simple":
    model = "claude-3-haiku"  # Fast, cost-effective
elif analysis["complexity"] == "medium":
    model = "claude-3-sonnet"  # Balanced
else:
    model = "gpt-4-turbo"     # Most capable
```

## 📈 Best Practices

### Code Quality

- **Clean Code**: Follow SOLID principles and clean code practices
- **Documentation**: Include comprehensive docstrings and comments
- **Error Handling**: Implement proper error handling and logging
- **Testing**: Generate tests with high coverage and edge cases
- **Security**: Follow security best practices and vulnerability scanning

### Performance

- **Optimization**: Generate optimized code with proper algorithms
- **Caching**: Implement caching strategies where appropriate
- **Async**: Use async/await for I/O operations
- **Memory**: Consider memory usage and potential leaks

### Maintainability

- **Modularity**: Generate modular and reusable code
- **Configuration**: Use configuration files and environment variables
- **Version Control**: Follow Git best practices and branching strategies
- **CI/CD**: Include automated testing and deployment pipelines

## 🤝 Support

### Documentation
- LangChain Documentation: https://docs.langchain.com/
- API Documentation: `http://localhost:8100/docs`
- Code Examples: `examples/dev-agent/`

### Community Resources
- LangChain GitHub: https://github.com/langchain-ai/langchain
- Development Best Practices: `docs/development/`
- Troubleshooting Guide: `docs/troubleshooting/`

### Monitoring & Logging

```bash
# Check service logs
docker-compose -f docker-compose.microservices.yml logs dev-agent

# Monitor performance
curl -X GET "http://localhost:8100/metrics"

# Health checks
curl -X GET "http://localhost:8100/health"
```

---

*This documentation covers the ConducoAI Development Agent Service, a specialized microservice for development tasks powered by LangChain's advanced AI capabilities.*
