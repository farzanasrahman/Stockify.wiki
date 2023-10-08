<h2>Python Coding Standards</h2>

<p>Python has some rules to make our code look nice and readable. Following these rules will help others understand our code easily and make working together on Python projects smoother. Here are the main things to remember:</p>

<h3>1. Indentation and Spacing</h3>

<p>In Python, we use spaces to organize our code instead of special symbols. It's important to use the same amount of spaces consistently. Most Python developers prefer using four spaces.</p>

<pre><code># Good indentation
if x &gt; 5:
    print("x is greater than 5")

# Avoid inconsistent indentation
if x &gt; 5:
  print("x is greater than 5")  # Not recommended
</code></pre>

<h3>2. Naming Things</h3>

<p>When naming variables, functions, and classes, choose names that make sense and are easy to read. Here's how:</p>

<ul>
  <li>Use lowercase for variables and functions (e.g., <code>my_variable</code>, <code>calculate_sum</code>).</li>
  <li>Use CapitalizedWords or CamelCase for class names (e.g., <code>MyClass</code>, <code>HTTPRequest</code>).</li>
  <li>Constants should be in ALL_CAPS (e.g., <code>PI</code>, <code>MAX_SIZE</code>).</li>
</ul>

<h3>3. Comments and Explanations</h3>

<p>We can add comments to explain our code in plain English. Also, use docstrings (triple-quoted text) to document modules, classes, functions, and methods.</p>

<pre><code># Single-line comment
variable = 42  # Assign 42 to the variable

def calculate_sum(a, b):
    """
    Calculate the sum of two numbers.
    
    Args:
        a (int): The first number.
        b (int): The second number.
        
    Returns:
        int: The sum of a and b.
    """
    return a + b
</code></pre>

<h3>4. Imports</h3>

<p>When using code from other places, we organize our imports like:</p>

<pre><code># Good import style
import os
import sys
import numpy as np
from my_module import my_function
</code></pre>


