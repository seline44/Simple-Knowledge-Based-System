# Simple Knowledge-Based System (KBS)

This project implements a simple **Knowledge-Based System (KBS)** using Python.  
It demonstrates how facts and rules can be stored and how new facts can be inferred using forward chaining.

---

## Description

The Knowledge-Based System consists of:
- A set of **facts**
- A list of **rules**
- An **inference engine** that applies rules to existing facts to deduce new information

The system checks each rule’s condition and, if satisfied, adds the corresponding conclusion as a new fact.

---

## How the System Works

1. Facts are added to the knowledge base.
2. Rules are defined using conditions and conclusions.
3. The inference engine evaluates the rules.
4. New facts are inferred and added to the knowledge base.

---

## Example Code Usage

```python
kb = KnowledgeBase()

kb.add_fact('It is raining')

kb.add_rule({
    'condition': lambda facts: 'It is raining' in facts,
    'conclusion': 'The ground is wet'
})

new_facts = kb.infer()

print("Newly inferred facts:", new_facts)
print("All facts:", kb.facts)

SAMPLE OUTPUT
Newly inferred facts: {'The ground is wet'}
All facts: {'It is raining', 'The ground is wet'}
