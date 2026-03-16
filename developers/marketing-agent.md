# ConducoAI Marketing Agent Service - Documentation

The ConducoAI Marketing Agent Service is a specialized microservice that handles marketing-related tasks using LangChain's powerful framework. It provides capabilities for content creation, campaign management, market analysis, social media management, and other marketing workflows.

## 🚀 Quick Start

### 1. Running the Marketing Agent Service

```bash
# Option 1: Run directly
cd services/agents/marketing-agent
python main.py

# Option 2: Run with Docker Compose (microservices)
docker-compose -f docker-compose.microservices.yml up marketing-agent

# Option 3: Run all microservices
docker-compose -f docker-compose.microservices.yml up
```

### 2. REST API Usage

Once the service is running on `localhost:8300`, you can interact with it:

```bash
# Process a marketing task
curl -X POST "http://localhost:8300/process" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Create social media campaign",
    "description": "Develop comprehensive social media campaign for product launch",
    "external_source": "internal",
    "external_id": "CAMPAIGN-001"
  }'

# Get agent capabilities
curl -X GET "http://localhost:8300/capabilities"

# Check service health
curl -X GET "http://localhost:8300/health"

# Get service status
curl -X GET "http://localhost:8300/status"
```

### 3. Direct Python Usage

```python
import asyncio
from langchain_marketing_agent import LangChainMarketingAgentService
from services.shared.base_service import TaskRequest

async def process_marketing_task():
    # Create marketing agent service
    marketing_agent = LangChainMarketingAgentService()
    
    # Create task request
    task = TaskRequest(
        title="Write blog post",
        description="Create SEO-optimized blog post about AI in marketing",
        external_id="BLOG-001",
        external_source="content_calendar"
    )
    
    # Process the task
    result = await marketing_agent.process_task(task)
    
    if result.success:
        print(f"✅ Task completed: {result.result['summary']}")
        print(f"📝 Content generated: {len(result.result.get('content_pieces', []))}")
        print(f"📊 Campaign strategy: {result.result.get('strategy_type', 'N/A')}")
    else:
        print(f"❌ Task failed: {result.error}")

asyncio.run(process_marketing_task())
```

## 🎯 Capabilities

### Core Marketing Capabilities

The marketing agent specializes in the following marketing tasks:

#### Content Creation
- **Blog Posts**: Create SEO-optimized blog content and articles
- **Social Media**: Generate engaging social media posts and updates
- **Email Marketing**: Write compelling email campaigns and newsletters
- **Website Copy**: Create landing page copy and product descriptions
- **Video Scripts**: Develop video scripts and storyboard content

#### Campaign Management
- **Campaign Strategy**: Develop comprehensive marketing campaign strategies
- **Multi-channel Planning**: Create coordinated multi-channel campaigns
- **Budget Allocation**: Optimize marketing spend across channels
- **Timeline Planning**: Create campaign timelines and milestones
- **Performance Tracking**: Set up KPI tracking and analytics

#### Market Analysis
- **Market Research**: Conduct market analysis and competitor research
- **Audience Analysis**: Analyse target audiences and personas
- **Trend Analysis**: Identify market trends and opportunities
- **Competitive Intelligence**: Analyse competitor strategies and positioning
- **Customer Insights**: Generate customer insights and behaviour analysis

#### Brand Management
- **Brand Strategy**: Develop and refine brand positioning strategies
- **Brand Guidelines**: Create brand voice and style guidelines
- **Content Guidelines**: Establish content creation guidelines
- **Messaging Framework**: Create consistent messaging frameworks
- **Brand Monitoring**: Monitor brand mentions and sentiment

### Supported Marketing Functions

#### Digital Marketing
- **SEO Optimization**: Create SEO-optimized content and meta descriptions
- **PPC Campaigns**: Develop pay-per-click ad copy and landing pages
- **Social Media Marketing**: Create platform-specific social media content
- **Email Marketing**: Design email sequences and automation workflows
- **Content Marketing**: Develop content calendars and distribution strategies

#### Traditional Marketing
- **Print Advertising**: Create print ad copy and designs
- **Direct Mail**: Design direct mail campaigns and copy
- **Event Marketing**: Plan and promote marketing events
- **Public Relations**: Write press releases and media pitches
- **Trade Shows**: Develop trade show materials and presentations

#### Analytics & Optimization
- **Marketing Analytics**: Analyse campaign performance and metrics
- **A/B Testing**: Create test variations and analyse results
- **Conversion Optimization**: Optimize conversion rates and user journeys
- **ROI Analysis**: Calculate and optimize marketing ROI
- **Attribution Modeling**: Develop marketing attribution models

#### Creative Services
- **Creative Briefs**: Write comprehensive creative briefs
- **Design Guidelines**: Create design guidelines and brand standards
- **Copywriting**: Generate compelling marketing copy
- **Storytelling**: Develop brand stories and narratives
- **Visual Content**: Plan visual content strategies

## 🔧 LangChain Integration

### LangChain Components Used

```python
from langchain_openai import ChatOpenAI
from langchain.agents import create_agent
from langchain.tools import tool
from langchain_core.messages import HumanMessage, SystemMessage
from langchain_core.prompts import ChatPromptTemplate
```

### Marketing Tools

The marketing agent provides specialized LangChain tools:

```python
@tool
def create_content(content_type: str, topic: str, audience: str) -> str:
    """Create marketing content for various channels"""
    return self._create_content_tool(content_type, topic, audience)

@tool
def develop_campaign_strategy(objectives: str, budget: str, timeline: str) -> str:
    """Develop comprehensive marketing campaign strategies"""
    return self._develop_campaign_strategy_tool(objectives, budget, timeline)

@tool
def analyze_market(target_audience: str, competitors: str) -> str:
    """Conduct market analysis and competitive research"""
    return self._analyze_market_tool(target_audience, competitors)

@tool
def optimize_seo(content: str, keywords: list) -> str:
    """Optimize content for search engines"""
    return self._optimize_seo_tool(content, keywords)

@tool
def create_social_media_calendar(platforms: list, content_themes: list) -> str:
    """Create social media content calendars"""
    return self._create_social_media_calendar_tool(platforms, content_themes)
```

### System Prompts

The marketing agent uses specialized system prompts for different marketing tasks:

```python
SYSTEM_PROMPTS = {
    "content_creation": """
    You are an expert marketing copywriter and content creator.
    Create engaging, persuasive, and brand-consistent content.
    Focus on audience needs, SEO best practices, and conversion optimization.
    Adapt tone and style for different platforms and audiences.
    """,
    
    "campaign_strategy": """
    You are an expert marketing strategist and campaign planner.
    Develop data-driven, multi-channel marketing strategies.
    Consider budget constraints, timeline requirements, and business objectives.
    Focus on ROI optimization and measurable results.
    """,
    
    "market_analysis": """
    You are an expert market researcher and business analyst.
    Conduct comprehensive market analysis and competitive intelligence.
    Use data-driven insights to identify opportunities and threats.
    Provide actionable recommendations for strategic decision-making.
    """,
    
    "brand_management": """
    You are an expert brand strategist and brand manager.
    Develop consistent brand positioning and messaging frameworks.
    Ensure brand consistency across all channels and touchpoints.
    Focus on building brand equity and customer loyalty.
    """
}
```

## 📊 Task Processing

### Request Analysis

The marketing agent analyzes incoming requests to determine:

```python
analysis = await marketing_agent._analyze_marketing_request(task)
print(f"Task Type: {analysis['task_type']}")
print(f"Complexity: {analysis['complexity']}")
print(f"Marketing Function: {analysis['marketing_function']}")
print(f"Target Audience: {analysis['target_audience']}")
```

### Task Types Supported

- **Content Creation**: Blog posts, social media, email campaigns, website copy
- **Campaign Strategy**: Multi-channel campaigns, budget planning, timeline development
- **Market Analysis**: Research, competitive analysis, trend identification
- **Brand Management**: Brand strategy, messaging, guidelines development
- **Performance Optimization**: SEO, conversion optimization, analytics

### Complexity Assessment

```python
complexity_levels = {
    "simple": {
        "description": "Basic content creation, social media posts, simple copywriting",
        "estimated_hours": 0.5-3,
        "examples": ["Write social media post", "Create email subject", "Update blog title"]
    },
    "medium": {
        "description": "Campaign planning, content strategy, market research",
        "estimated_hours": 3-12,
        "examples": ["Develop campaign strategy", "Create content calendar", "Competitive analysis"]
    },
    "complex": {
        "description": "Comprehensive campaigns, brand strategy, market entry planning",
        "estimated_hours": 12-50,
        "examples": ["Brand repositioning", "Market entry strategy", "Annual marketing plan"]
    }
}
```

## 🎛️ API Endpoints

| Endpoint | Method | Description |
|---------|--------|-------------|
| `/process` | POST | Process a marketing task |
| `/capabilities` | GET | Get agent capabilities and supported functions |
| `/status` | GET | Check service status and health |
| `/health` | GET | Service health check |
| `/analyse` | POST | Analyse marketing data without processing |

### Request Format

```json
{
  "title": "Create product launch campaign",
  "description": "Develop comprehensive marketing campaign for new AI product launch",
  "external_id": "CAMPAIGN-2024-001",
  "external_source": "product_team",
  "config": {
    "budget": "$50,000",
    "timeline": "3 months",
    "target_audience": "tech professionals",
    "channels": ["social", "email", "content", "ppc"]
  }
}
```

### Response Format

```json
{
  "success": true,
  "result": {
    "summary": "Created comprehensive product launch campaign strategy",
    "campaign_elements": [
      {
        "type": "strategy_document",
        "title": "Product Launch Campaign Strategy",
        "phases": ["Pre-launch", "Launch", "Post-launch"],
        "channels": ["Social Media", "Email Marketing", "Content Marketing", "PPC"]
      }
    ],
    "content_pieces": [
      {
        "type": "social_media",
        "platform": "LinkedIn",
        "content": "Excited to announce our revolutionary AI product...",
        "hashtags": ["#AI", "#Innovation", "#ProductLaunch"]
      }
    ],
    "kpi_recommendations": ["Awareness metrics", "Lead generation", "Conversion rate"],
    "budget_allocation": {"social": 30%, "content": 25%, "ppc": 35%, "email": 10%},
    "next_steps": ["Creative development", "Channel setup", "Analytics implementation"],
    "estimated_effort": "20 hours",
    "complexity": "complex"
  },
  "metadata": {
    "task_type": "campaign_strategy",
    "marketing_function": "campaign_management",
    "langchain_model_used": "claude-3-sonnet",
    "processing_time": "3.2s"
  }
}
```

## 🔗 Integrations

### Marketing Platforms

#### Social Media Management
```python
# Social media integrations
buffer_posts = await marketing_agent.social_integration.schedule_posts(content)
hootsuite_campaign = await marketing_agent.social_integration.create_campaign(campaign_data)
sprout_social_analytics = await marketing_agent.social_integration.get_analytics()
```

#### Email Marketing
```python
# Email marketing integrations
mailchimp_campaign = await marketing_agent.email_integration.create_campaign(campaign)
constant_contact_list = await marketing_agent.email_integration.update_segment(segment)
klaviyo_automation = await marketing_agent.email_integration.setup_automation(workflow)
```

#### Content Management
```python
# CMS integrations
wordpress_post = await marketing_agent.cms_integration.publish_post(post_data)
hubspot_landing_page = await marketing_agent.cms_integration.create_landing_page(page_data)
contentful_entry = await marketing_agent.cms_integration.update_entry(entry_id, content)
```

#### Analytics Platforms
```python
# Analytics integrations
google_analytics = await marketing_agent.analytics_integration.get_traffic_data()
adwords_performance = await marketing_agent.analytics_integration.get_ad_performance()
facebook_insights = await marketing_agent.analytics_integration.get_social_insights()
```

### External Services

#### SEO Tools
- **SEMrush**: Keyword research and competitive analysis
- **Ahrefs**: Backlink analysis and SEO insights
- **Moz**: SEO tools and domain authority tracking
- **Google Search Console**: Search performance data

#### Advertising Platforms
- **Google Ads**: PPC campaign management
- **Facebook Ads**: Social media advertising
- **LinkedIn Ads**: B2B advertising campaigns
- **Twitter Ads**: Promoted content and campaigns

#### Content Creation
- **Canva**: Design templates and visual content
- **Adobe Creative Cloud**: Professional design tools
- **Unsplash**: Stock photography and visuals
- **Grammarly**: Content proofreading and optimization

## 🚀 Deployment

### Environment Configuration

```bash
# Required environment variables
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key
PYTHONPATH=/app

# Marketing platform integrations
BUFFER_API_KEY=your_buffer_key
HOOTSUITE_API_KEY=your_hootsuite_key
MAILCHIMP_API_KEY=your_mailchimp_key
GOOGLE_ADS_API_KEY=your_google_ads_key

# Analytics and SEO tools
SEMRUSH_API_KEY=your_semrush_key
AHREFS_API_KEY=your_ahrefs_key
GOOGLE_ANALYTICS_API_KEY=your_ga_key
```

### Docker Deployment

```dockerfile
# services/agents/marketing-agent/Dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
EXPOSE 8300

CMD ["python", "main.py"]
```

### Scaling Considerations

```yaml
# docker-compose.microservices.yml
marketing-agent:
  build:
    context: .
    dockerfile: services/agents/marketing-agent/Dockerfile
  ports:
    - "8300:8300"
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

2. **"Content generation failed"**
   - Solution: Check request format and content requirements
   - Ensure target audience and platform are specified

3. **"Campaign strategy creation failed"**
   - Solution: Verify budget, timeline, and objectives parameters
   - Check marketing channel specifications

4. **"Marketing platform integration not working"**
   - Solution: Verify API credentials and platform permissions
   - Check rate limits and API quotas

### Debug Mode

```python
# Enable detailed logging
import logging
logging.basicConfig(level=logging.DEBUG)

# Check LangChain decisions
analysis = await marketing_agent._analyze_marketing_request(task)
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
    model = "gpt-4-turbo"     # Most capable for complex marketing tasks
```

## 📈 Best Practices

### Content Creation

- **Audience-Centric**: Focus on audience needs and pain points
- **Brand Consistency**: Maintain consistent brand voice and messaging
- **SEO Optimization**: Include relevant keywords and follow SEO best practices
- **Call-to-Action**: Include clear and compelling calls-to-action
- **Quality over Quantity**: Prioritize high-quality, engaging content

### Campaign Management

- **Data-Driven**: Base decisions on data and analytics
- **Multi-Channel**: Ensure consistent messaging across all channels
- **Testing**: Implement A/B testing for optimization
- **Budget Management**: Monitor and optimize marketing spend
- **Timeline Management**: Create realistic campaign timelines

### Performance Measurement

- **KPI Alignment**: Align KPIs with business objectives
- **Regular Monitoring**: Monitor campaign performance regularly
- **Attribution**: Use proper attribution models for measurement
- **ROI Focus**: Focus on return on investment and revenue impact
- **Continuous Optimization**: Continuously optimize based on performance data

## 🤝 Support

### Documentation
- LangChain Documentation: https://docs.langchain.com/
- API Documentation: `http://localhost:8300/docs`
- Marketing Best Practices: `docs/marketing/`
- Platform Integration Guides: `docs/integrations/`

### Community Resources
- LangChain GitHub: https://github.com/langchain-ai/langchain
- Marketing Communities: AMA, MarketingProfs, HubSpot Community
- Industry Blogs: Marketing Land, Content Marketing Institute
- Professional Development: Google Marketing Platform, HubSpot Academy

### Monitoring & Logging

```bash
# Check service logs
docker-compose -f docker-compose.microservices.yml logs marketing-agent

# Monitor performance
curl -X GET "http://localhost:8300/metrics"

# Health checks
curl -X GET "http://localhost:8300/health"

# Campaign performance
curl -X GET "http://localhost:8300/campaign-performance"
```

---

*This documentation covers the ConducoAI Marketing Agent Service, a specialized microservice for marketing tasks powered by LangChain's advanced AI capabilities and designed to support modern marketing operations with data-driven insights and creative excellence.*
