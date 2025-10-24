# Frequently Asked Questions (FAQ)

## General Questions

### What is this project about?

"Entropy Visualized" is an interactive Jupyter notebook that explores randomness through the lens of information theory and cryptography. It demonstrates how different random number generators work, how to test their quality, and when to use each type.

### Who is this for?

- **Students** learning about information theory, cryptography, or statistics
- **Educators** teaching random number generation concepts
- **Developers** who need to understand PRNG vs CSPRNG
- **Data Scientists** working with random sampling
- **Security Engineers** wanting to understand entropy sources
- **Anyone curious** about how computers generate randomness

### Do I need to be a mathematician to understand this?

No! I myself am not a mathematician :D. P.S: While the notebook includes mathematical formulas, it prioritizes:
- Visual explanations
- Practical examples
- Clear interpretations
- Step-by-step code

If you can read Python code and understand basic statistics, you'll be fine.

## Technical Questions

### What programming language is used?

Python 3.8+, with these main libraries:
- NumPy (numerical computing)
- Matplotlib (plotting)
- Seaborn (statistical visualization)
- SciPy (scientific computing)

### How long does it take to run?

On modern hardware (i5/i7, 8GB+ RAM):
- **2-5 minutes** for full execution
- Individual sections can be run in seconds

You can reduce sample sizes to speed up execution.

### Can I run this without installing anything?

Yes! You have several options:
1. **Google Colab** - Upload the notebook and run in browser
2. **Binder** - Click badge in README (coming soon)
3. **GitHub Codespaces** - Cloud development environment

### What hardware do I need?

**Minimum:**
- Dual-core CPU
- 2 GB RAM
- 100 MB storage

**Recommended:**
- Quad-core CPU
- 4+ GB RAM
- 500 MB storage

## Randomness Questions

### What's the difference between PRNG and CSPRNG?

**PRNG (Pseudo-Random Number Generator):**
- Deterministic algorithm
- Fast
- Predictable if you know the seed
- Use for: simulations, games, non-security applications

**CSPRNG (Cryptographically Secure PRNG):**
- Uses OS entropy sources
- Slower (10-20x)
- Unpredictable even with partial state knowledge
- Use for: passwords, keys, security tokens

### Why shouldn't I use `random` module for passwords?

Python's `random` module uses Mersenne Twister, which is:
- **Predictable** - Can be reverse-engineered from output
- **Deterministic** - Same seed always gives same sequence
- **Not designed for security** - Prioritizes speed over unpredictability

Use `secrets` module instead for security-critical randomness.

### Is any randomness "truly random"?

In this notebook, no - all sources are **pseudo-random** (deterministic):
- Computer algorithms are deterministic
- Even CSPRNG uses algorithmic entropy pools
- "True" randomness requires physical sources (quantum, atmospheric noise)

However, CSPRNGs are **unpredictable enough** for all practical security purposes.

### How do I know if my random numbers are "good"?

Good randomness should:
1. **Uniform distribution** - All values equally likely
2. **Independence** - No correlation between values
3. **Unpredictability** - Can't guess next value from previous ones
4. **Pass statistical tests** - Chi-square, runs test, etc.

This notebook implements 15+ tests to verify these properties.

## Implementation Questions

### Can I use the custom RNG implementations in production?

**No!** The LCG and Xorshift implementations are **for educational purposes only**:
- Not cryptographically secure
- May have undiscovered issues
- Not professionally reviewed

For production, use:
- Python's `secrets` module (built-in)
- `cryptography` library
- Other established cryptographic libraries

### How accurate is the Monte Carlo π estimation?

With default parameters (50,000 samples):
- Error: ~0.001-0.01 (0.1-1%)
- Confidence: 95%+

Accuracy improves with √n (sample size). To halve the error, you need 4x more samples.

### Why are some tests showing warnings?

Some statistical tests may show warnings when:
- Sample size is too small
- Expected frequencies are low
- Distributions have edge cases

This is normal and educational - the notebook explains what these mean.

## Usage Questions

### Can I modify the code?

**Yes!** The notebook is MIT licensed. You can:
- Modify parameters
- Add new tests
- Implement additional RNGs
- Create custom visualizations
- Use it for teaching/learning

Just maintain attribution and the license.

### Can I use this in my course?

**Absolutely!** This notebook is designed for education:
- Use in university courses
- Include in workshops
- Share with students
- Adapt for your curriculum

We'd love to hear how you're using it - open an issue to let us know!

### How do I cite this work?

See [CITATION.md](CITATION.md) for:
- BibTeX format
- APA, MLA, Chicago styles
- Plain text citation

### Can I contribute improvements?

**Yes, please!** See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- How to submit pull requests
- Coding standards
- What contributions we're looking for

## Results Questions

### Why do all algorithms "pass" the tests?

Because they're all **good quality** randomness generators:
- They're designed to produce uniform distributions
- Statistical tests verify distribution quality
- They pass because they work correctly

The difference is **security**, not **distribution quality**.

### Which RNG should I use for my project?

| Use Case | Recommendation |
|----------|----------------|
| **Security** | `secrets` module (CSPRNG) |
| **Simulations** | `random` module (Mersenne Twister) |
| **Games** | `random` module |
| **Machine Learning** | `numpy.random` (set seed for reproducibility) |
| **Blockchain** | Specialized VRF (Chainlink, etc.) |
| **Cryptography** | `secrets` or `cryptography` library |

### What if I need reproducible randomness for research?

Use PRNG with a fixed seed:

```python
import random
import numpy as np

# Set seeds for reproducibility
random.seed(42)
np.random.seed(42)

# Now your results will be reproducible
```

**But never do this for security applications!**

## Troubleshooting

### Notebook won't run / kernel crashes

**Try:**
1. Restart kernel: `Kernel` → `Restart`
2. Reduce sample sizes (change `N = 10000` to `N = 5000`)
3. Run cells individually to identify problematic cell
4. Check RAM usage (close other applications)
5. Update libraries: `pip install --upgrade -r requirements.txt`

### Plots not showing

**Try:**
1. Add `%matplotlib inline` to first code cell
2. Use different backend: `%matplotlib notebook`
3. Restart kernel and run all cells
4. Check if matplotlib is installed: `pip install matplotlib`

### "ModuleNotFoundError"

**Solution:**
```bash
pip install -r requirements.txt
```

If specific module missing:
```bash
pip install numpy matplotlib seaborn scipy
```

### Execution is very slow

**Solutions:**
1. Reduce sample sizes in code
2. Skip computationally expensive cells
3. Use fewer iterations in benchmarks
4. Close other applications
5. Run on more powerful hardware

## Advanced Questions

### How would I add my own RNG algorithm?

1. Implement a class with `random()` method:
```python
class MyRNG:
    def __init__(self, seed):
        self.state = seed
    
    def random(self):
        # Your algorithm here
        return value_between_0_and_1
```

2. Generate samples and test:
```python
my_rng = MyRNG(42)
samples = [my_rng.random() for _ in range(10000)]
```

3. Run all tests on your samples

### Can this detect biased RNGs?

Yes! The tests will flag:
- Non-uniform distributions (chi-square test)
- Sequential correlations (autocorrelation, runs test)
- Patterns (poker test, gap test)

Try creating a biased generator and see what happens!

### What statistical tests are missing?

Some advanced tests not included:
- Full NIST SP 800-22 suite (15+ tests)
- Dieharder battery (100+ tests)
- TestU01 suite (very comprehensive)
- Spectral test
- Birthday spacings test

These could be added in future versions.

## Getting Help

### Where can I ask questions?

1. **GitHub Issues** - For bugs and feature requests
2. **GitHub Discussions** - For questions and ideas
3. **Stack Overflow** - Tag with `jupyter`, `python`, `random`

### How do I report a bug?

1. Check existing issues first
2. Include:
   - Python version
   - Operating system
   - Complete error message
   - Steps to reproduce
3. Use bug report template

### How can I support this project?

-  Star the repository
-  Report bugs
-  Suggest features
- 📢 Share with others
-  Contribute code
-  Use in teaching and cite properly

---

## Still Have Questions?

Open an issue on GitHub with the "question" label, and we'll add it to this FAQ!
