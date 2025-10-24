# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-01-24

### Added
- Initial release of Entropy Visualized notebook
- Shannon entropy calculation and visualization
- PRNG vs CSPRNG comparison with security implications
- SHA256 hash distribution analysis
- Blockchain VRF simulation
- Autocorrelation analysis for sequential independence
- QQ plots for distribution testing
- Entropy over time visualization with biased coin simulation
- 2D and 3D entropy heatmaps

#### Algorithm Implementations
- Linear Congruential Generator (LCG) from scratch
- Xorshift PRNG from scratch
- Mersenne Twister (Python's random module)
- CSPRNG using secrets module
- SHA256-based deterministic randomness
- VRF simulation for blockchain applications

#### Statistical Tests
- Chi-square goodness-of-fit test
- Kolmogorov-Smirnov test
- Runs test for randomness
- Serial correlation test
- Gap test for event spacing
- Poker test for pattern frequencies
- Autocorrelation analysis (multiple lags)

#### Visualizations
- Distribution histograms (30+ plots)
- Entropy comparison bar charts
- 3D scatter plots for consecutive values
- Autocorrelation stem plots
- QQ plots with statistical annotations
- 2D heatmaps for visual randomness
- Time series entropy tracking
- Monte Carlo convergence plots
- Comprehensive test result dashboards

#### Performance Analysis
- Benchmarking suite for all RNG algorithms
- Throughput comparisons (numbers/second)
- Speed vs security trade-off analysis
- Performance visualization charts

#### Applications
- Monte Carlo simulation for π estimation
- Convergence analysis with sample size
- Visual demonstration of statistical methods

#### Documentation
- Comprehensive README.md with badges
- MIT License
- Contributing guidelines
- Requirements.txt with all dependencies
- .gitignore for Python projects
- Table of contents in notebook
- Quick start guide
- Formula appendix
- Citation information

### Security
- Clear warnings about random vs secrets module
- Security recommendations for different use cases
- Explanation of PRNG vs CSPRNG differences
- Real-world security implications

### Educational
- Mathematical formulas with LaTeX
- Detailed explanations between code cells
- Key insights and interpretations
- References to academic papers and books
- Links to external resources

## [Unreleased]

### Planned Features
- [ ] NIST SP 800-22 full test suite
- [ ] Quantum random number generator integration
- [ ] Real blockchain VRF data from Chainlink/Ethereum
- [ ] Interactive widgets with ipywidgets
- [ ] GPU-accelerated Monte Carlo
- [ ] Export results to PDF/HTML
- [ ] Additional PRNG algorithms (PCG, Philox)
- [ ] Dieharder test suite integration
- [ ] Hardware RNG integration (/dev/random)
- [ ] Comparative analysis across different hardware

### Known Issues
- None currently identified

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute to this project.

## Version Numbering

- **Major version** (X.0.0): Significant restructuring or breaking changes
- **Minor version** (1.X.0): New features, tests, or visualizations
- **Patch version** (1.0.X): Bug fixes, typos, minor improvements
