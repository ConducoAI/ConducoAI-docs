# ConducoAI HR Agent Service - Documentation

The ConducoAI HR Agent Service is a specialized microservice that handles HR-related tasks using LangChain's powerful framework. It provides capabilities for recruitment, employee management, performance reviews, compliance, and other HR workflows.

## 🚀 Quick Start

### 1. Running the HR Agent Service

```bash
# Option 1: Run directly
cd services/agents/hr-agent
python main.py

# Option 2: Run with Docker Compose (microservices)
docker-compose -f docker-compose.microservices.yml up hr-agent

# Option 3: Run all microservices
docker-compose -f docker-compose.microservices.yml up
```

### 2. REST API Usage

Once the service is running on `localhost:8200`, you can interact with it:

```bash
# Process an HR task
curl -X POST "http://localhost:8200/process" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Review employee performance",
    "description": "Conduct quarterly performance review for senior developer",
    "external_source": "internal",
    "external_id": "PERF-2024-Q1"
  }'

# Get agent capabilities
curl -X GET "http://localhost:8200/capabilities"

# Check service health
curl -X GET "http://localhost:8200/health"

# Get service status
curl -X GET "http://localhost:8200/status"
```

### 3. Direct Python Usage

```python
import asyncio
from langchain_hr_agent import LangChainHRAgentService
from services.shared.base_service import TaskRequest

async def process_hr_task():
    # Create HR agent service
    hr_agent = LangChainHRAgentService()
    
    # Create task request
    task = TaskRequest(
        title="Create job description",
        description="Create comprehensive job description for Senior Software Engineer position",
        external_id="JOB-001",
        external_source="internal"
    )
    
    # Process the task
    result = await hr_agent.process_task(task)
    
    if result.success:
        print(f"✅ Task completed: {result.result['summary']}")
        print(f"📝 Documents generated: {len(result.result.get('documents', []))}")
        print(f"📊 Analysis provided: {result.result.get('analysis_type', 'N/A')}")
    else:
        print(f"❌ Task failed: {result.error}")

asyncio.run(process_hr_task())
```

## 🎯 Capabilities

### Core HR Capabilities

The HR agent specializes in the following HR tasks:

#### Recruitment & Talent Acquisition
- **Job Descriptions**: Create comprehensive and compelling job descriptions
- **Interview Questions**: Generate role-specific interview questions and rubrics
- **Candidate Evaluation**: Assess candidate fit and qualifications
- **Offer Letters**: Draft personalized offer letters and employment agreements
- **Onboarding Plans**: Create structured onboarding programmes

#### Employee Management
- **Performance Reviews**: Conduct comprehensive performance evaluations
- **Goal Setting**: Help set SMART goals and development objectives
- **Career Pathing**: Design career progression paths and development plans
- **Training Programmes**: Create personalized training and development programmes
- **Succession Planning**: Identify and develop future leaders

#### HR Operations
- **Policy Documents**: Create and update HR policies and procedures
- **Compliance Check**: Ensure compliance with labour laws and regulations
- **Employee Handbook**: Maintain and update employee handbooks
- **Benefits Administration**: Explain and manage employee benefits
- **Record Keeping**: Organize and maintain HR records and documentation

#### Employee Relations
- **Conflict Resolution**: Provide guidance on workplace conflicts
- **Employee Engagement**: Design engagement initiatives and surveys
- **Communication**: Draft internal communications and announcements
- **Exit Interviews**: Conduct and analyse exit interviews
- **Workplace Culture**: Assess and improve workplace culture

### Supported HR Functions

#### Recruitment
- **Job Posting**: Write job postings for various platforms
- **Sourcing Strategy**: Develop candidate sourcing strategies
- **Interview Process**: Design structured interview processes
- **Assessment Tools**: Create skills assessment tools
- **Reference Checks**: Conduct reference check templates

#### Performance Management
- **Review Templates**: Create performance review templates
- **Feedback Systems**: Design 360-degree feedback systems
- **KPI Development**: Define key performance indicators
- **Improvement Plans**: Create performance improvement plans
- **Recognition Programmes**: Design employee recognition programmes

#### Learning & Development
- **Training Materials**: Create training content and materials
- **Skill Assessments**: Develop skill assessment frameworks
- **Mentorship Programmes**: Design mentorship and coaching programmes
- **E-Learning**: Create online learning modules
- **Workshop Planning**: Plan and organize training workshops

#### Compensation & Benefits
- **Salary Analysis**: Conduct salary benchmarking and analysis
- **Bonus Structures**: Design bonus and incentive programmes
- **Benefits Communication**: Explain benefits packages clearly
- **Total Rewards**: Create total rewards statements
- **Market Analysis**: Analyse compensation market trends

## 🔧 LangChain Integration

### LangChain Components Used

```python
from langchain_openai import ChatOpenAI
from langchain.agents import create_agent
from langchain.tools import tool
from langchain_core.messages import HumanMessage, SystemMessage
from langchain_core.prompts import ChatPromptTemplate
```

### HR Tools

The HR agent provides specialized LangChain tools:

```python
@tool
def create_job_description(role: str, requirements: str, company_info: str) -> str:
    """Create comprehensive job descriptions"""
    return self._create_job_description_tool(role, requirements, company_info)

@tool
def generate_interview_questions(role: str, experience_level: str) -> str:
    """Generate role-specific interview questions"""
    return self._generate_interview_questions_tool(role, experience_level)

@tool
def conduct_performance_review(employee_data: dict, review_period: str) -> str:
    """Conduct comprehensive performance reviews"""
    return self._conduct_performance_review_tool(employee_data, review_period)

@tool
def create_policy_document(policy_type: str, jurisdiction: str) -> str:
    """Create HR policy documents"""
    return self._create_policy_document_tool(policy_type, jurisdiction)

@tool
def analyze_employee_engagement(survey_data: dict) -> str:
    """Analyse employee engagement survey results"""
    return self._analyze_employee_engagement_tool(survey_data)
```

### System Prompts

The HR agent uses specialized system prompts for different HR tasks:

```python
SYSTEM_PROMPTS = {
    "recruitment": """
    You are an expert HR recruiter and talent acquisition specialist.
    Create compelling, inclusive, and legally compliant job descriptions and recruitment materials.
    Focus on attracting diverse candidates while clearly communicating role requirements.
    Follow EEOC guidelines and best practices for inclusive language.
    """,
    
    "performance_management": """
    You are an expert in performance management and organizational development.
    Provide constructive, objective, and actionable performance evaluations.
    Use specific examples and data-driven insights.
    Focus on employee growth and development while maintaining fairness.
    """,
    
    "hr_operations": """
    You are an HR operations expert specializing in compliance and policy.
    Create legally compliant and practical HR documents.
    Consider federal, state, and local regulations.
    Provide clear guidance for implementation and enforcement.
    """,
    
    "employee_relations": """
    You are an expert in employee relations and workplace culture.
    Provide empathetic, professional, and legally sound guidance.
    Focus on creating positive and productive work environments.
    Balance employee needs with business objectives.
    """
}
```

## 📊 Task Processing

### Request Analysis

The HR agent analyzes incoming requests to determine:

```python
analysis = await hr_agent._analyze_hr_request(task)
print(f"Task Type: {analysis['task_type']}")
print(f"Complexity: {analysis['complexity']}")
print(f"HR Function: {analysis['hr_function']}")
print(f"Compliance Requirements: {analysis['compliance_needs']}")
```

### Task Types Supported

- **Recruitment**: Job descriptions, interview questions, candidate evaluation
- **Performance Management**: Reviews, goal setting, feedback systems
- **HR Operations**: Policies, compliance, documentation
- **Employee Relations**: Conflict resolution, engagement, communication
- **Learning & Development**: Training, mentoring, career development
- **Compensation**: Salary analysis, benefits, total rewards

### Complexity Assessment

```python
complexity_levels = {
    "simple": {
        "description": "Basic HR tasks, template creation, routine communications",
        "estimated_hours": 0.5-2,
        "examples": ["Create job posting template", "Draft basic email", "Update handbook section"]
    },
    "medium": {
        "description": "Complex HR documents, analysis, multi-step processes",
        "estimated_hours": 2-8,
        "examples": ["Performance review system", "Compensation analysis", "Policy development"]
    },
    "complex": {
        "description": "Strategic HR initiatives, compliance reviews, organizational change",
        "estimated_hours": 8-40,
        "examples": ["Restructuring plan", "Compliance audit", "Culture transformation"]
    }
}
```

## 🎛️ API Endpoints

| Endpoint | Method | Description |
|---------|--------|-------------|
| `/process` | POST | Process an HR task |
| `/capabilities` | GET | Get agent capabilities and supported functions |
| `/status` | GET | Check service status and health |
| `/health` | GET | Service health check |
| `/analyse` | POST | Analyse HR data without processing |

### Request Format

```json
{
  "title": "Create comprehensive job description",
  "description": "Create job description for Senior Data Scientist position with remote work options",
  "external_id": "JOB-2024-001",
  "external_source": "internal",
  "config": {
    "department": "engineering",
    "level": "senior",
    "location": "remote",
    "salary_range": "$120k-$180k"
  }
}
```

### Response Format

```json
{
  "success": true,
  "result": {
    "summary": "Created comprehensive job description for Senior Data Scientist",
    "documents": [
      {
        "type": "job_description",
        "title": "Senior Data Scientist Job Description",
        "content": "We are seeking a talented Senior Data Scientist...",
        "sections": ["Role Overview", "Responsibilities", "Requirements", "Benefits"]
      }
    ],
    "compliance_notes": ["EEOC compliant", "Inclusive language verified"],
    "next_steps": ["Post to job boards", "Screen candidates", "Schedule interviews"],
    "estimated_effort": "2 hours",
    "complexity": "medium"
  },
  "metadata": {
    "task_type": "recruitment",
    "hr_function": "talent_acquisition",
    "langchain_model_used": "claude-3-sonnet",
    "processing_time": "1.8s"
  }
}
```

## 🔗 Integrations

### HR Systems

#### Applicant Tracking Systems (ATS)
```python
# ATS integrations
greenhouse_integration = await hr_agent.ats_integration.post_job(job_description)
lever_integration = await hr_agent.ats_integration.update_candidate_status(candidate_id, "interview")
workday_integration = await hr_agent.ats_integration.sync_candidates()
```

#### HR Information Systems (HRIS)
```python
# HRIS operations
bamboohr_data = await hr_agent.hris_integration.get_employee_data(employee_id)
workday_update = await hr_agent.hris_integration.update_performance_review(review_id)
adp_sync = await hr_agent.hris_integration.sync_compensation_data()
```

#### Performance Management Systems
```python
# Performance management
lattice_review = await hr_agent.performance_integration.create_review_cycle()
culture_amp_survey = await hr_agent.performance_integration.launch_engagement_survey()
15five_checkin = await hr_agent.performance_integration.setup_checkins()
```

### External Services

#### Legal & Compliance
- **Labour Law APIs**: Real-time compliance updates
- **Background Check Services**: Automated screening
- **E-Verify**: Employment eligibility verification
- **Tax Calculators**: Withholding and tax compliance

#### Communication Platforms
- **Slack**: Internal communications and notifications
- **Microsoft Teams**: Team collaboration and updates
- **Email**: Automated HR communications
- **Intranet**: Document publishing and updates

#### Analytics & Reporting
- **HR Analytics**: Workforce analytics and insights
- **Survey Tools**: Employee engagement and feedback
- **Time Tracking**: Attendance and hours tracking
- **Payroll Integration**: Compensation and benefits data

## 🚀 Deployment

### Environment Configuration

```bash
# Required environment variables
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key
PYTHONPATH=/app

# HR system integrations
GREENHOUSE_API_KEY=your_greenhouse_key
BAMBOOHR_API_KEY=your_bamboohr_key
WORKDAY_API_KEY=your_workday_key

# Compliance services
LABOR_LAW_API_KEY=your_labor_law_key
E_VERIFY_API_KEY=your_everify_key
```

### Docker Deployment

```dockerfile
# services/agents/hr-agent/Dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
EXPOSE 8200

CMD ["python", "main.py"]
```

### Scaling Considerations

```yaml
# docker-compose.microservices.yml
hr-agent:
  build:
    context: .
    dockerfile: services/agents/hr-agent/Dockerfile
  ports:
    - "8200:8200"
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

2. **"HR document generation failed"**
   - Solution: Check request format and required parameters
   - Ensure compliance requirements are specified

3. **"ATS integration not working"**
   - Solution: Verify API credentials and system permissions
   - Check ATS API endpoints and authentication

4. **"Compliance check failed"**
   - Solution: Update labour law databases and compliance rules
   - Verify jurisdiction settings and requirements

### Debug Mode

```python
# Enable detailed logging
import logging
logging.basicConfig(level=logging.DEBUG)

# Check LangChain decisions
analysis = await hr_agent._analyze_hr_request(task)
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
    model = "gpt-4-turbo"     # Most capable for complex HR tasks
```

## 📈 Best Practices

### Compliance & Legal

- **Legal Review**: Always have legal counsel review generated documents
- **Jurisdiction Awareness**: Consider federal, state, and local regulations
- **Documentation**: Keep records of all HR decisions and communications
- **Privacy**: Maintain employee confidentiality and data protection
- **Non-Discrimination**: Ensure all practices comply with EEOC guidelines

### Communication

- **Clear Language**: Use clear, simple, and unambiguous language
- **Tone**: Maintain professional and empathetic communication
- **Cultural Sensitivity**: Consider cultural differences and diversity
- **Consistency**: Ensure consistent messaging across all communications
- **Transparency**: Be transparent about policies and decisions

### Data Management

- **Accuracy**: Ensure all employee data is accurate and up-to-date
- **Security**: Protect sensitive HR data with appropriate security measures
- **Retention**: Follow data retention policies and legal requirements
- **Analytics**: Use data analytics to inform HR decisions
- **Reporting**: Generate regular reports for management and compliance

## 🤝 Support

### Documentation
- LangChain Documentation: https://docs.langchain.com/
- API Documentation: `http://localhost:8200/docs`
- HR Best Practices: `docs/hr/`
- Compliance Guidelines: `docs/compliance/`

### Community Resources
- LangChain GitHub: https://github.com/langchain-ai/langchain
- HR Professional Networks: SHRM, HRPA, CIPD
- Compliance Resources: Department of Labour, EEOC
- HR Technology: HR Tech Conference, HRIS vendors

### Monitoring & Logging

```bash
# Check service logs
docker-compose -f docker-compose.microservices.yml logs hr-agent

# Monitor performance
curl -X GET "http://localhost:8200/metrics"

# Health checks
curl -X GET "http://localhost:8200/health"

# Compliance status
curl -X GET "http://localhost:8200/compliance-status"
```

---

*This documentation covers the ConducoAI HR Agent Service, a specialized microservice for HR tasks powered by LangChain's advanced AI capabilities and designed to support modern HR operations with compliance and best practices.*
