# Pydantic for Structured LLM Outputs

A comprehensive guide demonstrating how **Pydantic** models provide type-safe, validated structured outputs from Large Language Models (LLMs).

## 📋 Table of Contents

- [Why Pydantic for Structured Outputs?](#why-pydantic-for-structured-outputs)
- [Forcing Models to Return Required Data Format](#forcing-models-to-return-required-data-format)
- [Tool Calling with Pydantic](#tool-calling-with-pydantic)
- [Implementation Approaches](#implementation-approaches)
- [Best Practices](#best-practices)

---

## Why Pydantic for Structured Outputs?

### 🎯 **Type Safety & Validation**

Pydantic automatically validates data types, formats, and constraints **before** your code processes the data:

```python
from pydantic import BaseModel, EmailStr, Field
from typing import Literal

class CustomerQuery(BaseModel):
    name: str
    email: EmailStr  # Automatically validates email format
    priority: Literal['high', 'medium', 'low']  # Only allows these values
    order_id: Optional[str] = Field(
        None,
        description="Order ID (format: ABC-12345)",
        pattern=r"^[A-Z]{3}-\d{5}$"  # Regex validation
    )
```

**Benefits:**
- ✅ **Catch errors early** - Invalid data fails at validation, not in production
- ✅ **Self-documenting** - Type hints and Field descriptions explain requirements
- ✅ **IDE support** - Autocomplete and type checking work perfectly
- ✅ **Runtime safety** - No more `KeyError` or type mismatches

### 🔒 **Guaranteed Data Structure**

Unlike parsing raw JSON strings, Pydantic **guarantees** the structure matches your model:

```python
# ❌ Without Pydantic - fragile and error-prone
response = llm_call()
data = json.loads(response)
if "email" in data and "@" in data["email"]:  # Manual validation
    email = data["email"]
else:
    raise ValueError("Invalid email")

# ✅ With Pydantic - automatic validation
response = llm_call()
customer_query = CustomerQuery.model_validate_json(response)
email = customer_query.email  # Guaranteed to be valid EmailStr
```

### 🛡️ **Built-in Error Handling**

Pydantic provides detailed error messages when validation fails:

```python
from pydantic import ValidationError

try:
    query = CustomerQuery.model_validate_json(llm_response)
except ValidationError as e:
    print(e.json(indent=2))
    # Shows exactly which fields failed and why
```

---

## Forcing Models to Return Required Data Format

### Method 1: Using Instructor (Recommended)

**Instructor** automatically converts Pydantic models to JSON schemas and enforces the LLM to return data matching your model:

```python
from openai import OpenAI
import instructor

# Patch the OpenAI client
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
client = instructor.patch(client)

# The LLM MUST return data matching CustomerQuery structure
response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": prompt}],
    response_model=CustomerQuery  # ← Forces this structure
)

# response is already a validated CustomerQuery instance!
print(type(response))  # <class '__main__.CustomerQuery'>
print(response.priority)  # Guaranteed to be 'high', 'medium', or 'low'
```

**How it works:**
1. Instructor converts your Pydantic model to a JSON schema
2. Sends the schema to the LLM as part of the system prompt
3. LLM generates JSON matching the schema
4. Instructor validates the response against your Pydantic model
5. Returns a validated instance or raises `ValidationError`

### Method 2: Using pydantic_ai

**pydantic_ai** provides a higher-level interface with automatic retry on validation errors:

```python
from pydantic_ai import Agent
import nest_asyncio
nest_asyncio.apply()

# Create an agent with enforced output type
agent = Agent(
    model="gpt-4o-mini",
    output_type=CustomerQuery  # ← Enforces this structure
)

# Run with automatic validation
response = agent.run_sync(user_prompt)
customer_query = response.output  # Validated CustomerQuery instance
```

**Advantages:**
- ✅ Automatic retry on validation failures
- ✅ Built-in error handling
- ✅ Supports multiple LLM providers (OpenAI, Anthropic, Google, etc.)

### Method 3: Manual Schema Injection

You can manually inject the JSON schema into your prompt:

```python
import json

# Get the JSON schema from your Pydantic model
schema = CustomerQuery.model_json_schema()

prompt = f"""
Analyze this customer query and return a JSON object matching this exact schema:
{json.dumps(schema, indent=2)}

Respond ONLY with valid JSON matching this schema.
"""

# Then validate the response
response = llm_call(prompt)
customer_query = CustomerQuery.model_validate_json(response)
```

---

## Tool Calling with Pydantic

### Defining Tool Arguments with Pydantic

Use Pydantic models to define tool parameters, ensuring the LLM provides valid arguments:

```python
from pydantic import BaseModel, EmailStr, Field, field_validator

class CheckOrderStatusArgs(BaseModel):
    order_id: str = Field(
        ...,
        description="Customer's order ID (format: ABC-12345)"
    )
    email: EmailStr = Field(
        ...,
        description="Customer's email address"
    )
    
    @field_validator("order_id")
    def validate_order_id(cls, order_id):
        import re
        pattern = r"^[A-Z]{3}-\d{5}$"
        if not re.match(pattern, order_id):
            raise ValueError(
                "order_id must be in format ABC-12345 "
                "(3 uppercase letters, dash, 5 digits)"
            )
        return order_id
```

### Registering Tools with OpenAI

Convert your Pydantic model to a tool definition:

```python
tool_definitions = [
    {
        "type": "function",
        "function": {
            "name": "check_order_status",
            "description": "Check the status of a customer's order",
            "parameters": CheckOrderStatusArgs.model_json_schema()  # ← Pydantic schema
        }
    }
]

# Use in OpenAI API call
response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": user_query}],
    tools=tool_definitions,
    tool_choice="auto"
)
```

### Validating Tool Call Arguments

When the LLM calls your tool, validate the arguments with Pydantic:

```python
def get_tool_outputs(tool_calls):
    tool_outputs = []
    for tool_call in tool_calls:
        if tool_call.function.name == "check_order_status":
            # Parse and validate arguments
            arguments = json.loads(tool_call.function.arguments)
            
            try:
                # Pydantic validates the arguments
                args = CheckOrderStatusArgs.model_validate(arguments)
                result = check_order_status(args)
                tool_outputs.append({
                    "tool_call_id": tool_call.id,
                    "output": result
                })
            except ValidationError as e:
                # Handle invalid arguments gracefully
                print(f"Invalid tool arguments: {e}")
                tool_outputs.append({
                    "tool_call_id": tool_call.id,
                    "output": {"error": f"Validation failed: {str(e)}"}
                })
    
    return tool_outputs
```

**Benefits:**
- ✅ **Type-safe tool arguments** - No more manual parsing
- ✅ **Automatic validation** - Invalid formats caught immediately
- ✅ **Self-documenting** - Field descriptions guide the LLM
- ✅ **Error handling** - Clear error messages when validation fails

---

## Implementation Approaches

### 1. **Basic Validation Pattern**

```python
def validate_llm_response(prompt, data_model, max_retries=3):
    """Validate LLM response with automatic retry on validation errors."""
    response_content = call_llm(prompt)
    
    for attempt in range(max_retries + 1):
        try:
            validated_data = data_model.model_validate_json(response_content)
            return validated_data, None
        except ValidationError as e:
            if attempt < max_retries:
                # Create retry prompt with error details
                retry_prompt = create_retry_prompt(
                    original_prompt=prompt,
                    original_response=response_content,
                    error_message=str(e)
                )
                response_content = call_llm(retry_prompt)
            else:
                return None, f"Max retries reached. Error: {e}"
```

### 2. **Instructor Pattern (Recommended)**

```python
from instructor import patch

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
client = patch(client)

# Automatic validation - no manual parsing needed
response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": prompt}],
    response_model=CustomerQuery
)

# response is already a validated CustomerQuery!
```

### 3. **pydantic_ai Pattern**

```python
from pydantic_ai import Agent

agent = Agent(
    model="gpt-4o-mini",
    output_type=CustomerQuery
)

response = agent.run_sync(prompt)
customer_query = response.output  # Validated instance
```

---

## Best Practices

### ✅ **Do's**

1. **Use Field descriptions** - Help the LLM understand requirements:
   ```python
   priority: Literal['high', 'medium', 'low'] = Field(
       ...,
       description="Priority level: 'high' for urgent issues, 'medium' for normal, 'low' for non-urgent"
   )
   ```

2. **Use Literal types** - Restrict to specific values:
   ```python
   category: Literal['refund_request', 'information_request', 'other']
   ```

3. **Add validators** - Enforce complex rules:
   ```python
   @field_validator("order_id")
   def validate_order_id(cls, order_id):
       # Custom validation logic
       return order_id
   ```

4. **Handle ValidationError** - Always catch and handle validation failures gracefully

5. **Use Optional fields** - Mark non-required fields as Optional:
   ```python
   order_id: Optional[str] = Field(None, description="Order ID if available")
   ```

### ❌ **Don'ts**

1. **Don't parse JSON manually** - Always use Pydantic validation
2. **Don't ignore ValidationError** - Handle errors explicitly
3. **Don't use generic dicts** - Use typed Pydantic models
4. **Don't skip Field descriptions** - They help the LLM generate correct data

---

## Example: Complete Workflow

```python
# 1. Define your Pydantic models
class CustomerQuery(BaseModel):
    name: str
    email: EmailStr
    query: str
    priority: Literal['high', 'medium', 'low']
    category: Literal['refund_request', 'information_request', 'other']

# 2. Use Instructor to get structured output
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
client = instructor.patch(client)

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": user_prompt}],
    response_model=CustomerQuery
)

# 3. Use the validated data with confidence
print(f"Priority: {response.priority}")  # Guaranteed to be valid
print(f"Category: {response.category}")  # Guaranteed to match Literal values
```

---

## Key Takeaways

1. **Pydantic enforces structure** - LLMs must return data matching your model
2. **Automatic validation** - Catch errors before they cause problems
3. **Type safety** - IDE support and runtime guarantees
4. **Self-documenting** - Models explain requirements to both LLMs and developers
5. **Error handling** - Detailed validation errors help debug issues

---

## Resources

- [Pydantic Documentation](https://docs.pydantic.dev/)
- [Instructor Documentation](https://jxnl.github.io/instructor/)
- [pydantic_ai Documentation](https://ai.pydantic.dev/)
- [DeepLearning.AI - Pydantic for LLM Workflows Course](https://learn.deeplearning.ai/courses/pydantic-for-llm-workflows/lesson/552uz/hands-on-project-introduction-video) - Comprehensive course on using Pydantic with LLMs

---

## License

This notebook and README are provided as educational examples for using Pydantic with LLMs.

