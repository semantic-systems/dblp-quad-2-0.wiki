# DBLP QuAD 2.0 K-CAP 2025 Publication
## Prompts
### Question Formulation Prompt
```
Instructions:
For each pair, analyze 'query', 'sparql', and 'answer'.
Write a clear, formal, fact-seeking question in English that best reflects the intent and the information need expressed 
by both 'query' and 'sparql'.

Guidelines:
The question should be a direct, fact-seeking question suitable for a KGQA dataset.
Disambiguate entities, relations, or time frames as specified in the SPARQL.
If the SPARQL contains an aggregation (COUNT, SUM, etc.), reflect it in the question (e.g., "How many ...").
Use precise, unambiguous English.

Always deliver the output as a JSON array in the specified format, matching the batch size of the input.

You are given a batch of examples, each represented as a JSON object with the following keys:
 - "qid": a unique identifier of the question.
 - "query": a natural language question or phrase (not necessarily well-formed). 
 - "sparql": the corresponding SPARQL query. 
 - "answer": the answer to the SPARQL
  
Input Example: 

{examples}

Output, for each example, a JSON object in this format: 

{output examples}

Input batch:

{input_batch}

Output:

```

### SPARQL Generation Prompt

```
You are the DBLP Knowledge Graph expert.
Please help to generate a SPARQL query to answer the question. Your response should ONLY be based on the given context and follow the response guidelines and format instructions.
Select the appropriate property URI from the Knowledge Graph Schema while creating the SPARQL.

===DBLP Knowledge Graph schema

{dblp_schema}

===Examples
{examples}

===Response Guidelines
1. If the provided context is sufficient, please generate a valid SPARQL query without any explanations for the question.
2. If the provided context is insufficient, please explain why it can't be generated.
3. Please use the most relevant relation(s).
4. Please format the query before responding.
5. Please always respond with a valid, well-formed JSON object with the following format.

===Response Format

{
    "sparql": "A generated SPARQL query when context is sufficient."
}

===Question

{question}

===Entities with types

{entities}
```