# Setup Guide

## Prerequisites

### Required Software
- **Python 3.8 or higher** ([Download](https://www.python.org/downloads/))
- **pip** (usually comes with Python)
- **Jupyter Notebook** (will be installed via requirements.txt)

### Optional but Recommended
- **Git** for version control
- **Virtual environment** tool (venv or conda)
- **VS Code** with Jupyter extension (alternative to browser-based Jupyter)

## Installation Methods

### Method 1: Standard Installation (Recommended)

```bash
# 1. Clone the repository
git clone https://github.com/ReservedSnow673/entropy-visualized.git
cd entropy-visualized

# 2. Create virtual environment (recommended)
python -m venv venv

# 3. Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
venv\Scripts\activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Launch Jupyter Notebook
jupyter notebook entropy_visualized.ipynb
```

### Method 2: Using Conda

```bash
# 1. Clone the repository
git clone https://github.com/ReservedSnow673/entropy-visualized.git
cd entropy-visualized

# 2. Create conda environment
conda create -n entropy python=3.9

# 3. Activate environment
conda activate entropy

# 4. Install dependencies
pip install -r requirements.txt

# 5. Launch Jupyter Notebook
jupyter notebook entropy_visualized.ipynb
```

### Method 3: Google Colab (No Installation Required)

1. Go to [Google Colab](https://colab.research.google.com/)
2. Click **File** → **Upload notebook**
3. Upload `entropy_visualized.ipynb`
4. Run the first cell to install dependencies:
   ```python
   !pip install numpy matplotlib seaborn scipy
   ```
5. Run all cells: **Runtime** → **Run all**

### Method 4: Binder (Interactive, No Setup)

Click the Binder badge in the README to launch an interactive version in your browser (coming soon).

## Verifying Installation

Run this command to verify all dependencies are installed:

```bash
python -c "import numpy, matplotlib, seaborn, scipy, jupyter; print('All dependencies installed successfully!')"
```

Expected output:
```
All dependencies installed successfully!
```

## Running the Notebook

### Option 1: Jupyter Notebook (Browser)
```bash
jupyter notebook entropy_visualized.ipynb
```
- Browser will open automatically
- Click **Kernel** → **Restart & Run All**

### Option 2: JupyterLab (Modern Interface)
```bash
jupyter lab entropy_visualized.ipynb
```

### Option 3: VS Code
1. Open VS Code
2. Install Jupyter extension
3. Open `entropy_visualized.ipynb`
4. Click **Run All** button

## Troubleshooting

### Issue: "jupyter: command not found"
**Solution:**
```bash
pip install jupyter
# or
pip install notebook
```

### Issue: "ModuleNotFoundError: No module named 'numpy'"
**Solution:**
```bash
pip install numpy matplotlib seaborn scipy
```

### Issue: Plots not displaying
**Solution:** Add this to the first code cell:
```python
%matplotlib inline
```

### Issue: Kernel crashes during execution
**Solution:** 
- Reduce sample sizes in the notebook
- Restart kernel and run cells individually
- Check available RAM (notebook needs ~500MB)

### Issue: "Permission denied" on macOS/Linux
**Solution:**
```bash
chmod +x venv/bin/activate
source venv/bin/activate
```

## Hardware Requirements

### Minimum
- **CPU:** Dual-core processor
- **RAM:** 2 GB
- **Storage:** 100 MB free space
- **OS:** Windows 7+, macOS 10.12+, Linux (any modern distro)

### Recommended
- **CPU:** Quad-core processor
- **RAM:** 4 GB
- **Storage:** 500 MB free space
- **OS:** Windows 10+, macOS 11+, Ubuntu 20.04+

## Execution Time

Expected runtimes on different hardware:

| Hardware | Total Runtime |
|----------|---------------|
| Modern laptop (i7, 16GB RAM) | 2-3 minutes |
| Average laptop (i5, 8GB RAM) | 3-5 minutes |
| Budget laptop (i3, 4GB RAM) | 5-10 minutes |
| Google Colab (free tier) | 3-4 minutes |

## Customization

### Reducing Runtime
To speed up execution, modify these parameters:

```python
# Change this:
N = 10000
samples = 50000

# To this:
N = 5000
samples = 25000
```

### Increasing Sample Size
For more accurate results (slower):

```python
# Change this:
N = 10000

# To this:
N = 100000  # 10x more samples
```

## Platform-Specific Notes

### Windows
- Use PowerShell or Command Prompt
- Backslashes in paths: `venv\Scripts\activate`
- May need to run as Administrator

### macOS
- Pre-installed Python may be outdated (use Homebrew)
- Install Xcode Command Line Tools if needed:
  ```bash
  xcode-select --install
  ```

### Linux
- Usually comes with Python 3
- May need to install pip separately:
  ```bash
  sudo apt-get install python3-pip  # Ubuntu/Debian
  sudo yum install python3-pip      # CentOS/RHEL
  ```

## Updating Dependencies

To update all dependencies to latest versions:

```bash
pip install --upgrade -r requirements.txt
```

## Uninstallation

To remove the project:

```bash
# Deactivate virtual environment
deactivate

# Remove project directory
cd ..
rm -rf entropy-visualized

# Remove virtual environment (if outside project)
rm -rf venv
```

## Getting Help

If you encounter issues:

1. Check [Troubleshooting](#troubleshooting) section
2. Search existing [GitHub Issues](https://github.com/ReservedSnow673/entropy-visualized/issues)
3. Create a new issue with:
   - Your OS and Python version
   - Complete error message
   - Steps to reproduce

For more help, see the [FAQ](FAQ.md) or [Contributing Guidelines](../community/CONTRIBUTING.md).

## Next Steps

After successful installation:
1. Read the [README.md](README.md) for project overview
2. Run the notebook: `jupyter notebook entropy_visualized.ipynb`
3. Explore and modify the code
4. Check out [CONTRIBUTING.md](CONTRIBUTING.md) to contribute

Happy exploring! 🎲
