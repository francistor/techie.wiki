Instal LMStudio locally

Choose a model and start as server (in "Developer" tab)

Install OpenAI python module `pip3 install OpenAI`

```python
client = OpenAI(
  base_url="http://localhost:1234/v1", api_key="not-needed")
completion = client.chat.completions.create(
  model="not-really-used",
  messages=[
    {"role": "system", "content": "Always answer in rhymes."},
    {"role": "user", "content": "Introduce yourself."}
  ],
  temperature=0.7,
  reasoning_effort=None
)
print(completion.choices[0].message)
```