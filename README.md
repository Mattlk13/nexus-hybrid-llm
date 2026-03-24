# nexus-hybrid-llm

🤖 Intelligent LLM router combining OpenAI GPT-5.2, Claude Sonnet 4, and Gemini 2.5 with smart task-based selection and automatic fallbacks.

## Features

- ✅ **Smart Model Selection**: Routes tasks to the best model automatically
- ✅ **3-Tier Fallback**: Never fails with automatic fallback chain
- ✅ **Cost Optimization**: Uses cheapest model that meets requirements
- ✅ **200K Context**: Claude for long-form content
- ✅ **Universal Key**: Single API key for all providers (Emergent LLM Key)

## Model Selection Logic

| Task Type | Selected Model | Reason |
|-----------|---------------|---------|
| Creative/Long-form | Claude Sonnet 4 | Best quality, 200K context |
| Code/Structured | GPT-5.2 | Excellent for code & JSON |
| Fast/Cheap | Gemini 2.5 Flash | Ultra-fast, 1M context, $0.15 input |

## Installation

```python
pip install emergentintegrations
```

## Usage

```python
from nexus_hybrid_llm import HybridLLMService

llm = HybridLLMService()

# Automatic model selection
result = await llm.generate(
    prompt="Write a creative story",
    task_type="creative"  # Routes to Claude
)

# Cost-optimized
result = await llm.generate_with_cost_optimization(
    prompt="Quick answer",
    max_cost_per_1m_tokens=1.0  # Routes to Gemini
)

# With fallback
result = await llm.generate(
    prompt="Generate code",
    task_type="code",
    fallback=True  # If GPT-5.2 fails, tries Gemini then Claude
)
```

## License

MIT © Mattlk13
